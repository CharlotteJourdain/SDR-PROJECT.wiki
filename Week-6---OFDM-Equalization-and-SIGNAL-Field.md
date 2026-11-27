# Week 6 – Channel Equalization and SIGNAL Field Decoding

## 1. Objective

The objective of Week 6 was to understand the **channel equalization** stage of the IEEE 802.11 OFDM receiver and the decoding of the **SIGNAL field**.

Following the project guide and Sections 2.6 and 2.7 of the reference article [1], the main questions studied were:

- What does the `OFDM Equalize Symbols` module do?
- How is the channel estimated and compensated?
- Why is the implementation described in the reference article limited to BPSK and QPSK?
- Which other functions are performed by this block?
- How is an IEEE 802.11 frame organized and delimited?
- What is the SIGNAL field?
- Which information is transmitted in the SIGNAL field and why is it necessary?
- How is the SIGNAL field encoded and decoded?

An experimental analysis was also performed to directly observe the effect of channel equalization on the received constellation.

---

## 2. Position of Channel Equalization in the Receiver

After the synchronization stages studied during the previous weeks, the receiver has already:

1. detected the beginning of a Wi-Fi frame;
2. estimated and corrected the frequency offset;
3. aligned the OFDM symbols using the Long Training Field (LTF);
4. removed the cyclic prefix;
5. grouped the samples into vectors of 64 samples;
6. transformed each OFDM symbol into the frequency domain using a 64-point FFT;
7. corrected the residual phase offset using the pilot subcarriers.

The frequency-domain samples are then processed by the `OFDM Equalize Symbols` functionality implemented in our receiver by the **WiFi Frame Equalizer**.

The received value on one subcarrier can be represented as:

```math
Y[k] = H[k]X[k] + N[k]
```

where:

- `X[k]` is the transmitted constellation symbol;
- `H[k]` is the complex channel response for subcarrier `k`;
- `N[k]` represents noise;
- `Y[k]` is the received frequency-domain value.

Even after synchronization, the received constellation can therefore still be strongly distorted by the channel.

---

## 3. Channel Estimation Using the Long Training Symbols

The receiver must estimate the channel response `H[k]` before it can recover the transmitted symbols.

IEEE 802.11 provides known **Long Training Symbols (LTS)** in the preamble. Because the receiver knows the transmitted LTS values in advance, it can compare the received LTS with their expected values and estimate the channel.

In the Least-Squares (`LS`) equalizer used in our flowgraph, the first two LTS symbols are used for this estimation.

The relevant part of `ls.cc` is:

```cpp
if (n == 0) {
    std::memcpy(d_H, in, 64 * sizeof(gr_complex));

} else if (n == 1) {
    double signal = 0;
    double noise = 0;

    for (int i = 0; i < 64; i++) {
        if ((i == 32) || (i < 6) || (i > 58)) {
            continue;
        }

        noise += std::pow(std::abs(d_H[i] - in[i]), 2);
        signal += std::pow(std::abs(d_H[i] + in[i]), 2);

        d_H[i] += in[i];
        d_H[i] /= LONG[i] * gr_complex(2, 0);
    }

    d_snr = 10 * std::log10(signal / noise / 2);
}
```

For the first LTS (`n == 0`), the received FFT values are stored in `d_H`.

For the second LTS (`n == 1`), the two received training symbols are combined. Since the transmitted LTS sequence `LONG[i]` is known, the channel response can be estimated approximately as:

```math
\hat{H}[k] =
\frac{Y_{LTS1}[k] + Y_{LTS2}[k]}
{2X_{LTS}[k]}
```

Using two identical training symbols rather than only one provides a more robust estimate in the presence of noise.

The code also estimates the SNR from the difference and sum of the two LTS observations.

---

## 4. Equalization of the DATA Subcarriers

Once the channel has been estimated, the following OFDM symbols can be corrected.

The relevant operation in `ls.cc` is:

```cpp
symbols[c] = in[i] / d_H[i];
bits[c] = mod->decision_maker(&symbols[c]);
```

The equalized symbol is therefore approximately:

```math
\hat{X}[k] =
\frac{Y[k]}{\hat{H}[k]}
```

If the channel estimate is accurate:

```math
\hat{H}[k] \approx H[k]
```

and, ignoring noise:

```math
\hat{X}[k]
\approx
\frac{H[k]X[k]}{H[k]}
=
X[k]
```

The objective of the equalizer is therefore to remove the complex gain introduced by the channel and recover constellation points close to their transmitted positions.

The function:

```cpp
mod->decision_maker(&symbols[c])
```

then associates each equalized constellation point with a valid symbol of the modulation constellation.

---

## 5. Removal of Unused, DC and Pilot Subcarriers

A 64-point FFT produces **64 frequency-domain values**, but not all of them contain payload data.

The LS implementation contains:

```cpp
if ((i == 11) || (i == 25) || (i == 32) ||
    (i == 39) || (i == 53) ||
    (i < 6) || (i > 58)) {
    continue;
}
```

The block therefore excludes:

- the **four pilot subcarriers**;
- the **DC subcarrier**;
- the **guard / unused subcarriers**.

Only the **48 DATA subcarriers** remain for payload processing.

This explains why the equalizer receives vectors corresponding to the 64 FFT bins but provides 48 DATA constellation symbols for the following decoding stages.

---

## 6. Other Functions Performed in the Equalization Stage

The equalization stage performs more than a simple division by the estimated channel.

Its main functions include:

- phase correction using the pilot subcarriers;
- channel estimation using the Long Training Symbols;
- channel equalization of the DATA subcarriers;
- SNR estimation;
- removal of DC, guard and pilot subcarriers;
- reduction from 64 FFT bins to 48 DATA subcarriers;
- constellation decisions according to the modulation used by the frame.

This stage therefore forms the transition between the synchronized FFT output and the actual digital decoding of the transmitted information.

---

## 7. Why Does the Reference Article Mention a BPSK/QPSK Limitation?

Section 2.6 of the 2013 reference article explains an important limitation of the implementation described by the authors.

The magnitude of the channel response must also be corrected. This becomes especially important for higher-order modulations such as **16-QAM and 64-QAM**, because information is encoded not only in the phase of a constellation point but also in its magnitude.

The implementation described in the article assumes that the magnitude response across the subcarriers has a **sinc-shaped behavior** and performs its correction based on this assumption.

However, the authors observed that the actual shape can depend on the transmitter and hardware filters.

An inaccurate magnitude estimate can significantly move 16-QAM or 64-QAM points between their different amplitude levels.

BPSK and QPSK are more tolerant to this particular problem because their constellation decisions do not rely on several distinct amplitude levels in the same way.

For this reason, the receiver implementation described in the 2013 article was restricted to **BPSK and QPSK**, and the authors identified improved channel estimation as necessary for reliable higher-order modulation.

---

# 8. Experimental Analysis of Channel Equalization

To verify the role of the equalizer experimentally, we analyzed the recorded signal:

`Sample1_20MHz_Channel36.bin`

with:

- sampling rate: **20 MHz**;
- IEEE 802.11 channel: **36**;
- FFT size: **64**;
- channel estimation based on the **two Long Training Symbols**.

The objective was to compare the DATA constellation **before channel equalization** and **after Least-Squares channel equalization**.

The analysis detected **239 candidate bursts**, of which **192 frames** were retained for the controlled constellation comparison.

---

## 8.1 Estimated Channel Response

For every accepted frame, the channel response was estimated from the two LTS symbols.

The average magnitude of the estimated channel response was then calculated for the active subcarriers.


<p align="center">
  <img src="https://github.com/user-attachments/assets/2aae2602-a71d-4764-9243-cdafa07be778" alt="Estimated channel response" width="700">
  <br>
  <strong>Figure 1 – Estimated channel magnitude across the active OFDM subcarriers.</strong>
</p>


The estimated magnitude is clearly not constant across frequency.

This means that the channel does not affect all OFDM subcarriers in the same way: some subcarriers are attenuated more strongly than others.

A single global amplitude correction would therefore not be sufficient.

Instead, OFDM channel equalization applies a correction independently to each active subcarrier using its estimated channel coefficient.

---

## 8.2 Constellation Before and After Equalization

The DATA subcarriers were then extracted before equalization and compared with the same DATA subcarriers after division by the estimated channel response.



<p align="center">
  <img src="https://github.com/user-attachments/assets/223331dc-9c61-475f-b7ba-d768125c5391" alt="Channel equalization comparison" width="850">
  <br>
  <strong>Figure 2 – DATA constellation before and after LS channel equalization.</strong>
</p>



Before equalization, the received constellation is strongly distorted.

Instead of two compact BPSK clusters, the samples are spread over the complex plane because each subcarrier has experienced a different complex channel coefficient.

After applying:

```math
\hat{X}[k] =
\frac{Y[k]}{\hat{H}[k]}
```

two clear clusters appear around the expected BPSK constellation points **-1 and +1**.

The experiment therefore provides a direct visualization of the purpose of channel equalization.

---

## 8.3 Quantitative Evaluation Using EVM

The improvement was quantified using the RMS **Error Vector Magnitude (EVM)** relative to the nearest BPSK constellation point.

The measured values were:

| Condition | RMS EVM |
|---|---:|
| Before channel equalization | 0.9033 |
| After LS channel equalization | 0.1949 |

The relative improvement is:

```math
\frac{0.9033 - 0.1949}{0.9033} \times 100
=
78.42\%
```

Therefore, the measured EVM reduction is approximately **78.4%**.

The large reduction in EVM confirms quantitatively what can be observed in the constellation: compensating the estimated channel response significantly restores the transmitted BPSK symbols.

This experiment is different from the Week 5 experiment. In Week 5, the effect of **pilot-based residual phase correction** was studied after channel equalization. Here, the objective is specifically to isolate and demonstrate the effect of **channel equalization itself**.

---

# 9. From the PHY Frame to the MAC Frame

It is important to distinguish between the **PHY transmission structure** and the **802.11 MAC frame**.

At the physical layer, an IEEE 802.11a OFDM transmission can be represented as:

```text
+-------------------+-------------------+---------------------------+
|     PREAMBLE      |      SIGNAL       |            DATA           |
+-------------------+-------------------+---------------------------+
| Short + Long      | 1 OFDM symbol     | Variable number of OFDM   |
| Training Fields   | BPSK, rate 1/2    | symbols                   |
+-------------------+-------------------+---------------------------+
```

The preamble allows the receiver to detect and synchronize with the transmission.

The SIGNAL symbol then tells the receiver how the following DATA portion must be interpreted.

Inside the DATA portion is the information that ultimately contains the MAC frame.

A general IEEE 802.11 MAC frame contains fields such as:

```text
+---------------+-------------+----------+----------+----------+
| Frame Control | Duration/ID | Address1 | Address2 | Address3 |
+---------------+-------------+----------+----------+----------+
| Sequence Ctrl | Address4*   | Frame Body / Data             |
+---------------+-------------+-------------------------------+
| FCS                                                   |
+-------------------------------------------------------+
```

The exact fields depend on the type of 802.11 frame, and the fourth address is only present in specific configurations.

The **Frame Control** field identifies information such as the frame type and subtype.

The address fields identify the relevant transmitter, receiver, source, destination and/or BSSID depending on the frame configuration.

The **FCS (Frame Check Sequence)** at the end of the MAC frame is used for error detection.

---

## 10. How Can a Receiver Delimit a Frame?

From a general Computer Networks point of view, a receiver needs a method to determine:

1. where a frame begins;
2. where the frame ends.

Different communication systems can use mechanisms such as:

- special start/end patterns;
- explicit length information;
- byte or bit stuffing when reserved delimiter patterns are used;
- physical-layer synchronization sequences.

IEEE 802.11 OFDM uses physical synchronization together with explicit length information.

### Beginning of the transmission

The known training sequences in the **preamble** allow the physical receiver to detect the arrival of a transmission and synchronize with it.

This corresponds to the synchronization stages studied during Weeks 1–4.

### Length of the transmission

The following **SIGNAL field contains LENGTH information** describing the following PSDU.

Conceptually, the receiver follows:

```text
Preamble
   |
   v
Detect and synchronize with the transmission
   |
   v
SIGNAL
   |
   v
Obtain RATE + LENGTH
   |
   v
Determine how DATA must be decoded
   |
   v
Recover the MAC frame
```

---

# 11. The SIGNAL Field

## 11.1 Position of the SIGNAL Field

According to Section 2.7 of the reference article, every transmission begins with the short and long training sequences, followed immediately by the **SIGNAL field**.

The SIGNAL field occupies **one OFDM symbol**.

Its purpose is to describe how the following DATA symbols must be decoded.

---

## 11.2 Information Carried by the SIGNAL Field

The legacy IEEE 802.11a SIGNAL field contains **24 bits**:

| Field | Number of bits | Purpose |
|---|---:|---|
| RATE | 4 | Indicates the modulation/coding rate of DATA |
| Reserved | 1 | Reserved bit |
| LENGTH | 12 | Indicates the PSDU length |
| Parity | 1 | Error detection for the SIGNAL information |
| Tail | 6 | Returns the convolutional encoder to the zero state |
| **Total** | **24** | |

The two most important fields for the following receiver stages are **RATE** and **LENGTH**.

### RATE

The RATE bits tell the receiver which modulation and coding configuration is used for the following DATA symbols.

The receiver needs this information before it can demodulate and decode the payload correctly.

### LENGTH

The LENGTH field indicates the length of the following PSDU.

It allows the receiver to determine the amount of information associated with the current transmission.

---

## 11.3 Why Is This Information Necessary?

The receiver cannot assume that every frame uses the same modulation, coding rate or payload length.

Before decoding DATA, it therefore needs to answer two questions:

> How should the following symbols be decoded?

and:

> How much data is contained in the transmission?

The SIGNAL field provides this information at the beginning of every transmission.

---

# 12. Why Is SIGNAL Always BPSK with Coding Rate 1/2?

There is an important logical problem.

The SIGNAL field tells the receiver which modulation and coding scheme is used for DATA.

However, the receiver must first decode SIGNAL itself.

Therefore, SIGNAL cannot use an unknown modulation configuration.

IEEE 802.11 solves this by transmitting SIGNAL using a **fixed and robust configuration**:

- **BPSK modulation**;
- **convolutional coding rate 1/2**.

Because this configuration is known in advance, every compatible receiver knows how to decode the SIGNAL symbol before knowing the modulation of the following DATA symbols.

The decoding sequence is therefore:

```text
Known SIGNAL configuration
          |
          v
Decode SIGNAL using BPSK, rate 1/2
          |
          v
Recover RATE and LENGTH
          |
          v
Configure payload decoding
          |
          v
Decode DATA
```

---

# 13. SIGNAL Field Encoding

The SIGNAL information contains **24 uncoded bits**.

The SIGNAL field uses a convolutional coding rate of **1/2**.

Therefore, each uncoded bit produces two coded bits:

```text
24 uncoded bits × 2 = 48 coded bits
```

An IEEE 802.11a OFDM symbol contains exactly **48 DATA subcarriers**.

With BPSK, each constellation symbol represents **one coded bit**.

Therefore:

```text
48 coded bits
       |
       v
48 BPSK constellation symbols
       |
       v
48 DATA subcarriers
       |
       v
1 OFDM SIGNAL symbol
```

This explains why the complete SIGNAL field fits into one OFDM symbol.

---

# 14. SIGNAL Field Decoding in the Receiver

Section 2.7 of the reference article describes the next receiver stage as `OFDM Decode Signal`.

The decoding process can be summarized as:

```text
Equalized SIGNAL constellation
              |
              v
         BPSK decisions
              |
              v
        De-interleaving
              |
              v
   Convolutional code decoding
              |
              v
      Recover SIGNAL bits
              |
              v
      Check RATE validity
              |
              v
         Check parity
              |
              v
       Extract LENGTH
              |
              v
Configure DATA/payload decoder
```

The reference article explains that the SIGNAL field is considered successfully decoded when:

- the RATE field contains a valid value;
- the parity bit is correct.

After successful decoding, the receiver associates the stream with information containing the **encoding configuration and frame length**.

The following payload decoder can then use this information to correctly interpret the DATA symbols.

---

# 15. Relation Between PHY and MAC Processing

Week 6 represents an important transition in the receiver.

During the previous weeks, most operations concerned physical synchronization and signal correction:

```text
Frame detection
      |
      v
Frequency synchronization
      |
      v
Symbol alignment
      |
      v
FFT
      |
      v
Phase correction
      |
      v
Channel equalization
```

After equalization and SIGNAL decoding, the receiver finally knows how the actual payload is organized:

```text
SIGNAL decoding
      |
      v
RATE + LENGTH
      |
      v
DATA decoding
      |
      v
Recovered 802.11 MAC frame
```

The receiver is therefore moving from physical-layer synchronization and signal processing toward the reconstruction and interpretation of MAC-layer frames.

---

# 16. Answers to the Week 6 Guide Questions

### What does the OFDM Equalize Symbols module do?

It estimates and compensates the complex channel response affecting each OFDM subcarrier.

Using the known Long Training Symbols, the receiver estimates the channel and then calculates:

```math
\hat{X}[k] =
\frac{Y[k]}{\hat{H}[k]}
```

to recover the transmitted constellation symbols.

### Why is the implementation limited to BPSK and QPSK modulation?

The implementation described in the 2013 reference article assumes a particular magnitude shape for the channel response.

The authors observed that this assumption was not sufficiently reliable across different transmitters.

This is especially problematic for 16-QAM and 64-QAM because their constellation decisions depend strongly on different magnitude levels.

Therefore, the implementation described in the article was restricted to BPSK and QPSK.

### Which other functions are performed in this block?

The equalization stage also performs or contributes to:

- phase correction;
- channel estimation;
- SNR estimation;
- removal of guard subcarriers;
- removal of the DC subcarrier;
- removal of pilot subcarriers;
- conversion from 64 FFT bins to 48 DATA symbols;
- constellation decisions.

### How is an IEEE 802.11 transmission delimited?

The physical-layer preamble provides a known structure that allows the receiver to detect and synchronize with the beginning of the transmission.

The SIGNAL field then provides the payload length required to process the following DATA.

### What is the SIGNAL field?

It is a single OFDM symbol located immediately after the preamble.

It contains information required to decode the following DATA symbols.

### Which information is sent in SIGNAL?

The main information is:

- **RATE**: modulation/coding configuration;
- **LENGTH**: PSDU length;

together with reserved, parity and tail bits.

### Why is this information necessary?

Without RATE, the receiver would not know how to decode DATA.

Without LENGTH, it would not know the amount of payload information associated with the current transmission.

### How is SIGNAL encoded?

The 24 SIGNAL bits are convolutionally encoded with rate **1/2**, producing **48 coded bits**.

These 48 bits are transmitted using BPSK over the 48 DATA subcarriers of **one OFDM symbol**.

---

# 17. Conclusion

During Week 6, the channel equalization and SIGNAL decoding stages of the IEEE 802.11 OFDM receiver were studied.

The main conclusions are:

- the wireless channel introduces a different complex gain on each OFDM subcarrier;
- the receiver estimates this channel using the known Long Training Symbols;
- the LS equalizer compensates the channel by dividing each received DATA subcarrier by its estimated channel coefficient;
- the block removes the DC, pilot and guard subcarriers and retains the 48 DATA subcarriers;
- experimentally, channel equalization reduced the measured RMS EVM from **0.9033 to 0.1949**, corresponding to an improvement of approximately **78.4%**;
- the SIGNAL field follows the training sequences and is transmitted using **BPSK with coding rate 1/2**;
- its RATE and LENGTH information tells the receiver how the following DATA symbols must be decoded and how much payload information is present;
- decoding SIGNAL therefore forms the link between physical-layer synchronization/equalization and the decoding of the actual IEEE 802.11 MAC frame.

The next stage is the decoding of the DATA payload and the reconstruction of the MAC frame.

---

## References

[1] B. Bloessl, M. Segata, C. Sommer and F. Dressler, **“An IEEE 802.11a/g/p OFDM Receiver for GNU Radio,”** SRIF 2013, Sections 2.6 and 2.7.

[2] A. Aguiar, **“Guide to Work through the 802.11a Receiver Article,”** Digital Communications – SDR Project, Week 6.

[3] `gr-ieee802-11`, GNU Radio IEEE 802.11 receiver implementation, Least-Squares equalizer (`ls.cc`).

[4] IEEE 802.11a PHY frame and SIGNAL field format.

[5] IEEE 802.11 MAC frame format.