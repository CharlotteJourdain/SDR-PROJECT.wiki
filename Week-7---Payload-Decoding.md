# Week 7 – Payload Decoding, De-interleaving and Descrambling

## 1. Objective

The objective of Week 7 was to understand how the payload of an IEEE 802.11 OFDM frame is decoded after synchronization, FFT and equalization.

The main points studied were:

- the internal operations performed by the `WiFi Decode MAC` block;
- the number of symbols processed for each OFDM symbol;
- digital demodulation;
- de-interleaving;
- convolutional decoding and puncturing;
- descrambling;
- recovery of the scrambler state;
- reconstruction of the PSDU;
- interpretation of decoded MAC frames.

Several experiments were also performed to verify the de-interleaving and descrambling operations and to observe real decoded MAC frames.

---

## 2. Position of Payload Decoding in the Receiver

At this stage of the receiver, synchronization, FFT, phase correction and channel equalization have already been performed.

The relevant part of our current receiver is:

```text
WiFi Sync Long
      ↓
Stream to Vector
      ↓
FFT
      ↓
WiFi Frame Equalizer
      ↓
WiFi Decode MAC
      ↓
WiFi Parse MAC
      ↓
Message Debug
```

During this week, the `WiFi Parse MAC` block was added after `WiFi Decode MAC`. A second `Message Debug` block was used to observe the PDU after MAC parsing while keeping the original output of `WiFi Decode MAC` available for debugging.

<p align="center">
  <img src="https://github.com/user-attachments/assets/419b9d68-36e7-45ac-bcda-761b6a9407fb" width="95%">
  <br>
  <strong>Figure 1 – Receiver flowgraph used during Week 7.</strong>
</p>

### Difference with the receiver shown in the article

The receiver architecture used in the original 2013 article is slightly different from the current GNU Radio implementation.

The article shows approximately:

```text
OFDM Equalize Symbols
        ↓
OFDM Decode Signal
        ↓
OFDM Decode MAC
        ↓
OFDM Parse MAC
```

In the current implementation used in this project, SIGNAL field decoding is already integrated inside `WiFi Frame Equalizer`.

Therefore, our flowgraph contains:

```text
WiFi Frame Equalizer
        ↓
WiFi Decode MAC
        ↓
WiFi Parse MAC
```

The functions are still present, but some of them have been reorganized between blocks compared with the receiver described in the article.

---

## 3. Operations Performed During Payload Decoding

Section 2.8 of the article divides payload decoding into several main operations:

```text
Demodulation
      ↓
De-interleaving
      ↓
Convolutional decoding / puncturing
      ↓
Descrambling
      ↓
PSDU reconstruction
```

The current implementation follows the same general decoding chain.

Inside `decode_mac.cc`, the main sequence is:

```cpp
deinterleave();

uint8_t* decoded =
    d_decoder.decode(&d_ofdm, &d_frame, d_deinterleaved_bits);

descramble(decoded);
```

After these operations, the frame checksum is verified and a GNU Radio PDU is generated.

---

# 4. Digital Demodulation

## 4.1 How many constellation symbols are processed?

An IEEE 802.11 OFDM symbol contains:

- 64 FFT subcarriers;
- 48 DATA subcarriers;
- 4 pilot subcarriers;
- DC and unused guard subcarriers.

After equalization and removal of the pilots, DC and guard carriers, one OFDM DATA symbol therefore contains **48 useful constellation symbols**.

This is why the input of `WiFi Decode MAC` is organized in vectors of 48 values.

In the current implementation:

```cpp
gr::io_signature::make(1, 1, 48)
```

and each OFDM symbol is copied using:

```cpp
std::memcpy(
    d_rx_symbols + (copied * 48),
    in,
    48
);
```

Therefore:

> **48 constellation decisions are processed for each OFDM DATA symbol because IEEE 802.11 uses 48 DATA subcarriers.**

---

## 4.2 Can the value 48 be changed?

Not without changing the physical layer structure of the receiver.

The value 48 is not an arbitrary implementation parameter. It comes directly from the IEEE 802.11 OFDM structure.

Changing only this value would cause the receiver to group the DATA subcarriers incorrectly and would break the following decoding operations.

The modulation changes the **number of bits represented by each constellation symbol**, but not the number of DATA subcarriers.

For example:

| Modulation | Bits per subcarrier | Coded bits per OFDM symbol |
|---|---:|---:|
| BPSK | 1 | 48 |
| QPSK | 2 | 96 |
| 16-QAM | 4 | 192 |
| 64-QAM | 6 | 288 |

Therefore, an OFDM symbol still contains 48 DATA constellation points, but each point can represent a different number of bits.

---

## 4.3 Actual digital demodulation process

The article describes `OFDM Decode MAC` as receiving 48 complex constellation points and converting them into values representing the received bits.

The current implementation is slightly different.

In our version, `WiFi Frame Equalizer` already performs the constellation decision. Its output toward `WiFi Decode MAC` therefore contains symbol decisions rather than the original complex constellation points.

Inside `WiFi Decode MAC`, the corresponding bits are extracted with:

```cpp
for (int i = 0; i < d_frame.n_sym * 48; i++) {

    for (int k = 0; k < d_ofdm.n_bpsc; k++) {

        d_rx_bits[i * d_ofdm.n_bpsc + k] =
            !!(d_rx_symbols[i] & (1 << k));
    }
}
```

The number of extracted bits depends on `n_bpsc`, the number of coded bits represented by one constellation symbol.

For example:

```text
BPSK → 1 bit per constellation symbol
QPSK → 2 bits per constellation symbol
```

This converts the received modulation symbols into the coded bit sequence required by the channel decoder.

---

# 5. De-interleaving

## 5.1 Why is interleaving used?

Before transmission, the coded bits are interleaved.

The objective is to change their order so that adjacent coded bits are distributed over different positions in the OFDM symbol.

This is useful because a localized disturbance can corrupt several nearby transmitted bits. Without interleaving, these errors could also be adjacent in the convolutionally coded sequence.

Interleaving distributes them.

At the receiver, the inverse operation is required:

```text
Received interleaved bits
          ↓
    De-interleaver
          ↓
Original coded-bit ordering
          ↓
   Viterbi decoder
```

The article states that the permutation depends on the Modulation and Coding Scheme (MCS) and that the same permutation is applied to every OFDM symbol of a frame.

---

## 5.2 De-interleaving implementation

The current `decode_mac.cc` implementation calculates two permutations.

```cpp
int n_cbps = d_ofdm.n_cbps;
int s = std::max(d_ofdm.n_bpsc / 2, 1);

for (int j = 0; j < n_cbps; j++) {

    first[j] =
        s * (j / s)
        + ((j + int(floor(16.0 * j / n_cbps))) % s);
}

for (int i = 0; i < n_cbps; i++) {

    second[i] =
        16 * i
        - (n_cbps - 1)
        * int(floor(16.0 * i / n_cbps));
}
```

The received bits are then reordered using:

```cpp
d_deinterleaved_bits[
    i * n_cbps + second[first[k]]
] =
    d_rx_bits[i * n_cbps + k];
```

This operation is repeated for every OFDM symbol in the frame.

---

# 6. Experiment 1 – De-interleaving Mapping

To better understand the permutation, the de-interleaving algorithm was reproduced in Python.

The experiment was first performed for BPSK.

For BPSK:

```text
n_bpsc = 1
n_cbps = 48
```

The program obtained:

```text
Coded bits per OFDM symbol: 48
Unique output positions: 48
```

The first positions were:

```text
Received → De-interleaved

0  → 0
1  → 16
2  → 32
3  → 1
4  → 17
5  → 33
...
```


<p align="center">
  <img src="https://github.com/user-attachments/assets/d48ae6ec-40ff-40f1-a470-72b9dcaa1ced" width="90%">
  <br>
  <strong>Figure 2 – De-interleaving mapping for BPSK.</strong>
</p>

### Analysis

The figure clearly shows that the received bits are not simply copied sequentially.

For example, the first three received positions are moved to positions:

```text
0 → 0
1 → 16
2 → 32
```

The next received bit returns to position 1.

The 48 output positions are all unique. Therefore, the operation is a permutation: no coded bit is lost and no position is duplicated.

---

# 7. Experiment 2 – Influence of the Modulation

The experiment was repeated for QPSK.

For QPSK:

```text
n_bpsc = 2
n_cbps = 96
```

The result was:

```text
Coded bits per OFDM symbol: 96
Unique output positions: 96
```


<p align="center">
  <img src="https://github.com/user-attachments/assets/6f20db3a-6f6e-481c-a575-51388058ae44" width="90%">
  <br>
  <strong>Figure 3 – De-interleaving mapping for QPSK.</strong>
</p>

### Analysis

The QPSK permutation contains 96 positions instead of 48 because each of the 48 DATA subcarriers now represents two coded bits.

Again:

```text
Number of input positions  = 96
Number of unique outputs   = 96
```

The permutation is therefore complete and bijective.

The comparison between BPSK and QPSK also confirms that the de-interleaver must adapt to the modulation used by the frame.

---

# 8. Experiment 3 – Comparison of Modulation and Coding Schemes

The four modulation and coding schemes discussed and experimentally supported by the receiver described in the original article were compared:

- BPSK 1/2;
- BPSK 3/4;
- QPSK 1/2;
- QPSK 3/4.

The following parameters were obtained:

| MCS | Bits/subcarrier | Coded bits/symbol | Useful data bits/symbol |
|---|---:|---:|---:|
| BPSK 1/2 | 1 | 48 | 24 |
| BPSK 3/4 | 1 | 48 | 36 |
| QPSK 1/2 | 2 | 96 | 48 |
| QPSK 3/4 | 2 | 96 | 72 |

The Python experiment also gave:

```text
BPSK 1/2 = BPSK 3/4: True
QPSK 1/2 = QPSK 3/4: True
```


<p align="center">
  <img src="https://github.com/user-attachments/assets/0167a2a3-6a94-41e4-9e4d-a99896b6a18d" width="90%">
  <br>
  <strong>Figure 4 – Comparison of the four MCS considered in the original receiver article.</strong>
</p>

### Analysis

An important result is that changing only the coding rate does not change the de-interleaving mapping for a given modulation.

For example:

```text
BPSK 1/2 → 48 coded bits/symbol
BPSK 3/4 → 48 coded bits/symbol
```

Both therefore use the same BPSK permutation.

However, the number of useful information bits changes:

```text
BPSK 1/2 → 24 useful bits/symbol
BPSK 3/4 → 36 useful bits/symbol
```

The same observation applies to QPSK:

```text
QPSK 1/2 → 48 useful bits/symbol
QPSK 3/4 → 72 useful bits/symbol
```

Therefore:

> **The modulation determines the number of coded bits that must be de-interleaved, while the coding rate determines how many useful information bits are obtained after channel decoding.**

The current GNU Radio implementation also contains parameters for 16-QAM and 64-QAM. This experiment was intentionally focused on BPSK and QPSK because these are the four configurations discussed as supported by the historical receiver in the article.

---

# 9. Convolutional Decoding and Puncturing

After de-interleaving, the bits are passed to the channel decoder:

```cpp
uint8_t* decoded =
    d_decoder.decode(
        &d_ofdm,
        &d_frame,
        d_deinterleaved_bits
    );
```

The purpose of the convolutional decoder is to recover the information bits from the redundant coded sequence.

The coding rate determines the amount of redundancy.

For example:

```text
Rate 1/2
1 information bit → approximately 2 coded bits
```

With puncturing, some coded bits are intentionally omitted during transmission, allowing higher coding rates such as 3/4.

Therefore, the decoder must know the MCS obtained from the SIGNAL field before decoding the payload.

This information determines parameters such as:

```text
n_bpsc → coded bits per constellation symbol
n_cbps → coded bits per OFDM symbol
n_dbps → useful data bits per OFDM symbol
```

---

# 10. Descrambling

## 10.1 Why is scrambling used?

Before transmission, the DATA bits are scrambled.

Scrambling changes the transmitted bit pattern and avoids long deterministic sequences of identical bits.

At the receiver, the inverse operation must be performed to reconstruct the original DATA sequence.

The IEEE 802.11 scrambler uses a **7-bit shift register**, meaning that there are:

\[
2^7 = 128
\]

possible register states.

This creates an important problem:

> How can the receiver descramble the frame if the transmitter does not explicitly send the scrambler state?

---

## 10.2 Using the SERVICE field

The beginning of the DATA field contains the SERVICE field.

The first bits of the SERVICE field are known to be zero before scrambling.

The receiver can therefore use the first seven decoded scrambled SERVICE bits to reconstruct the state required to continue the descrambling operation.

In the current implementation:

```cpp
int state = 0;

for (int i = 0; i < 7; i++) {

    if (decoded_bits[i]) {

        state |= 1 << (6 - i);
    }
}
```

The descrambling feedback is then calculated using:

```cpp
feedback =
    (!!(state & 64))
    ^ (!!(state & 8));

bit =
    feedback
    ^ (decoded_bits[i] & 0x1);
```

and the register is updated:

```cpp
state =
    ((state << 1) & 0x7e)
    | feedback;
```

The historical article describes the same principle using the known SERVICE bits, although the implementation described in the article used a lookup table. The current implementation reconstructs the required state directly from the first seven decoded bits.

---

# 11. Experiment 4 – Scrambling and Descrambling Verification

A Python experiment was created to reproduce the scrambling and descrambling process.

A known bit sequence was generated with:

```text
16 SERVICE bits = 0
+
known payload bits
```

A non-zero transmitter scrambler state was selected:

```text
Initial transmitter state = 93
```

After scrambling, the first seven scrambled SERVICE bits were:

```text
0110110
```

From these bits, the receiver reconstructed the state:

```text
Recovered receiver state = 54
```

The recovered state is not expected to be equal to 93 because the shift register has already evolved while processing the first seven bits.

The important result is the final reconstructed sequence:

```text
Original and recovered sequences identical: True
Bit errors after descrambling: 0
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/f5606e5c-509f-42a5-8d10-0330b58d53d3" width="95%">
  <br>
  <strong>Figure 5 – Verification of the IEEE 802.11 scrambling and descrambling process.</strong>
</p>

### Analysis

The figure contains three sequences:

1. the original DATA bits;
2. the scrambled transmitted sequence;
3. the sequence recovered by the receiver.

The scrambled sequence is clearly different from the original sequence.

However, after state recovery and descrambling:

```text
Recovered bits = Original bits
```

with:

```text
0 bit errors
```

This verifies experimentally why the receiver does not need the scrambler state to be transmitted explicitly.

The known SERVICE bits provide enough information to reconstruct the state required to descramble the rest of the frame.

---

# 12. Experiment 5 – Decoding Real Frames

The receiver was then executed using the recorded Wi-Fi signal.

With `WiFi Decode MAC` debug enabled, the receiver showed the complete decoding process.

For example:

```text
Decode MAC: frame start -- len 241 symbols 82 encoding 0
...
received complete frame - decoding
psdu size241
```

This shows that the block:

1. detects the beginning of a new frame;
2. obtains its length and encoding from the metadata;
3. determines the required number of OFDM symbols;
4. accumulates these symbols;
5. starts payload decoding when the complete frame has been received.

Decoded payloads also contained readable information such as:

```text
UniFi-IT
```

and:

```text
MikroTik-1FB42F
```

This confirms that the receiver does not only detect OFDM frames: it successfully reconstructs the PSDU.

---

# 13. MAC Frame Parsing

To further inspect the decoded frames, a `WiFi Parse MAC` block was added after `WiFi Decode MAC`.

The new branch was:

```text
WiFi Decode MAC
       │
       ├────────→ Message Debug
       │
       └────────→ WiFi Parse MAC
                         ↓
                  Message Debug
```

`WiFi Parse MAC` interprets the decoded IEEE 802.11 MAC header and can identify information such as:

- frame type;
- frame subtype;
- sequence number;
- MAC addresses;
- SSID for Beacon frames.

During the experiment, several successfully decoded Beacon frames were observed.

| SSID | Type | Subtype | Sequence number | SNR |
|---|---|---|---:|---:|
| UniFi-IT | Management | Beacon | 1938 | 27.90 dB |
| UniFi-IT | Management | Beacon | 1940 | 29.92 dB |
| MikroTik-1FB42F | Management | Beacon | 286 | 14.46 dB |
| UniFi-IT | Management | Beacon | 1942 | 30.50 dB |

### Analysis

This experiment confirms the complete processing chain:

```text
Recorded RF samples
       ↓
Frame detection
       ↓
Synchronization
       ↓
FFT
       ↓
Equalization
       ↓
Payload decoding
       ↓
MAC parsing
       ↓
Management / Beacon / SSID
```

The receiver was able to recover Beacon frames from at least two different access points.

The `MikroTik-1FB42F` Beacon was successfully decoded with an SNR of approximately **14.46 dB**, while the observed `UniFi-IT` Beacons had SNR values between approximately **27.9 dB and 30.5 dB**.

Only a partial receiver run was used for this observation, so these four frames should be interpreted as examples of successfully parsed frames rather than as a statistical distribution of all frames in the recording.

---

# 14. Complete Payload Decoding Chain

The complete Week 7 decoding process can now be summarized as:

```text
48 DATA subcarriers
        ↓
Constellation decisions
        ↓
Bit extraction according to modulation
        ↓
De-interleaving
        ↓
Convolutional / Viterbi decoding
        ↓
Puncturing handling
        ↓
Descrambling
        ↓
PSDU reconstruction
        ↓
CRC verification
        ↓
GNU Radio PDU
        ↓
MAC frame parsing
```

Each stage removes one transformation that was applied at the transmitter.

---

# 15. Answers to the Week 7 Questions

## Which abstract receiver blocks are within OFDM Decode MAC?

The main logical operations are:

```text
Demodulation / bit extraction
De-interleaving
Convolutional decoding and puncturing handling
Descrambling
PSDU reconstruction
CRC verification
PDU generation
```

---

## How many constellation symbols are demodulated at once?

One OFDM DATA symbol contains **48 DATA constellation symbols**, corresponding to the 48 DATA subcarriers.

The number 48 is fixed by the IEEE 802.11 OFDM structure.

---

## Why 48?

The 64 FFT bins are not all used for DATA.

After removing:

- pilot subcarriers;
- DC;
- guard / unused subcarriers;

48 DATA subcarriers remain.

---

## Can this number be changed?

Not independently while remaining compatible with the same IEEE 802.11 OFDM physical layer.

Changing the modulation changes the number of bits represented by each of the 48 constellation symbols, but not the number of DATA subcarriers.

---

## What is the input and output of digital demodulation?

Conceptually:

```text
Constellation symbols
        ↓
Digital demodulation
        ↓
Coded bits
```

In the current implementation, the constellation decision is already performed in `WiFi Frame Equalizer`.

`WiFi Decode MAC` then extracts the corresponding coded bits according to `n_bpsc`.

---

## What is de-interleaving?

De-interleaving restores the original ordering of coded bits after the transmitter has permuted them.

Its purpose is to allow the convolutional decoder to operate on the original coded sequence and to reduce the effect of localized transmission errors.

---

## Does the de-interleaving depend on the MCS?

Yes.

The permutation depends on parameters including:

```text
n_bpsc
n_cbps
```

Our experiment showed:

```text
BPSK → 48 coded bits/symbol
QPSK → 96 coded bits/symbol
```

Changing only the coding rate from 1/2 to 3/4 did not change the mapping for a given modulation.

---

## What is scrambling / descrambling?

Scrambling modifies the DATA bit sequence before transmission to avoid long deterministic bit patterns.

Descrambling reverses this transformation at the receiver.

---

## How can the receiver descramble without explicitly knowing the initial scrambler state?

The receiver exploits the known beginning of the SERVICE field.

The first seven bits are known before scrambling, so the corresponding received scrambled bits provide the information required to reconstruct the state needed for the remainder of the descrambling process.

Our experiment verified this mechanism with:

```text
Original and recovered sequences identical: True
Bit errors after descrambling: 0
```

---

### Which fields of the received frames are used and how?

During payload decoding and MAC parsing, the receiver relies on specific fields from both the physical-layer (PHY) framing and the recovered IEEE 802.11 MAC frame:

#### 1. PHY `SIGNAL` Field (decoded prior to payload processing)
* **`RATE` (4 bits):** Identifies the modulation and coding scheme (MCS) used for the `DATA` symbols (e.g., BPSK 1/2, QPSK 1/2). It configures the parameters `n_bpsc`, `n_cbps`, and `n_dbps` required for bit extraction, de-interleaving, and convolutional decoding.
* **`LENGTH` (12 bits):** Specifies the length of the PSDU in bytes. `WiFi Decode MAC` uses this value together with `n_dbps` to compute how many OFDM symbols belong to the current frame (`n_sym`) and how many bytes must be extracted after descrambling.
* **Parity bit and `RATE` validity:** Used to verify that the `SIGNAL` header was decoded reliably before trusting `RATE` and `LENGTH` to process the payload.

#### 2. `DATA` Field – `SERVICE` Field
* **`SERVICE` (16 bits at the start of `DATA`):** Its first 7 bits are set to zero before scrambling at the transmitter. After convolutional decoding, the receiver reads the first 7 scrambled `SERVICE` bits to reconstruct the 7-bit LFSR state of the descrambler so it can correctly descramble the remaining bits of the frame.

#### 3. Recovered IEEE 802.11 MAC Frame Fields (processed in `WiFi Parse MAC` / CRC check)
* **Frame Control:** Identifies the protocol version, frame type (e.g., Management, Control, Data), and subtype (such as Beacon frames).
* **Address fields (`Address 1`, `Address 2`, `Address 3`, and `Address 4` when present):** Identify the receiver, transmitter, destination, source, and/or BSSID depending on the frame type.
* **Sequence Control:** Provides the sequence and fragment numbers used to track frames and detect duplicates.
* **Frame Body:** Contains the higher-layer payload or management information elements (such as the SSID in Beacon frames).
* **FCS (Frame Check Sequence – 4 bytes):** Used to verify frame integrity via CRC-32 so corrupted frames are discarded rather than accepted as valid MAC PDUs.

# 16. Conclusion

During Week 7, the complete payload decoding stage of the IEEE 802.11 receiver was studied.

The `WiFi Decode MAC` block processes the information from the 48 DATA subcarriers of each OFDM symbol and performs the operations required to recover the transmitted PSDU.

The de-interleaving experiment showed that BPSK and QPSK require different permutation sizes because they carry respectively 48 and 96 coded bits per OFDM symbol. Changing the coding rate modifies the number of useful data bits but does not change the de-interleaving mapping for a fixed modulation.

The descrambling experiment demonstrated that the receiver can reconstruct the original sequence without explicit transmission of the scrambler state. The original sequence was recovered with **0 bit errors**.

Finally, the complete receiver was tested on the recorded Wi-Fi signal. Real IEEE 802.11 Beacon frames were successfully decoded and parsed, including frames from `UniFi-IT` and `MikroTik-1FB42F`.

These results confirm the complete path from equalized OFDM symbols to decoded and interpretable IEEE 802.11 MAC frames.

---

## References

[1] B. Bloessl et al., *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, Section 2.8 – Frame Decoding.

[2] A. Aguiar, *Digital Communications – SDR Project – Guide to Work through the 802.11a Receiver Article*, Week 7.

[3] `gr-ieee802-11`, current GNU Radio implementation, `lib/decode_mac.cc`.

[4] `gr-ieee802-11`, current GNU Radio implementation, `lib/frame_equalizer_impl.cc`.

[5] `gr-ieee802-11`, current GNU Radio implementation, `lib/utils.cc`.

[6] `gr-ieee802-11`, current GNU Radio implementation, `lib/parse_mac.cc`.