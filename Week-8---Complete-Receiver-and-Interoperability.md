# Week 8 – Complete IEEE 802.11 OFDM Receiver and Interoperability

## 1. Objectives

During the previous weeks, the different stages of the IEEE 802.11 OFDM receiver were studied separately: frame detection, synchronization, symbol alignment, phase correction, channel equalization and payload decoding.

The objective of Week 8 was to bring these different elements together and validate the **complete receiver**.

According to the project guide, the main objectives of this week were to:

1. Complete our understanding of the decoding process described in Section 2.8 of the reference paper.
2. Test the IEEE 802.11 receiver with a **real Wi-Fi access point**.
3. Verify that real over-the-air frames can be received and decoded.
4. Observe and identify successfully decoded IEEE 802.11 MAC frames.
5. Study the interoperability experiments presented in the reference paper and compare them with our own receiver.

Two complementary approaches were used during this week.

First, previously recorded baseband captures were analysed offline. This allowed us to study frame timing and identify candidate OFDM transmissions using repeatable data.

Then, an **ADALM-Pluto SDR** was connected directly to the GNU Radio receiver. The receiver was tuned to **5.18 GHz**, allowing us to test the complete processing chain with real over-the-air Wi-Fi transmissions.

The second experiment was particularly important because it moved the project from the analysis of prerecorded samples to a complete receiver operating on signals acquired directly from the RF environment.

---

## 2. Experimental Environment

The Week 8 work used:

- GNU Radio Companion with the `gr-ieee802-11` receiver blocks;
- recorded complex baseband `.bin` captures for offline analysis;
- an **ADALM-Pluto SDR** for over-the-air reception;
- a sample rate of **20 MS/s**;
- Python with NumPy and Matplotlib for offline analysis;
- Wireshark for MAC frame inspection.

The first part of the work was based on recorded captures obtained on channel 6 at **2.437 GHz**.

One of the main recordings analysed contained approximately **1.6 GB of complex `fc32` samples**, corresponding to 10 seconds of acquisition at 20 MS/s.

<p align="center">
  <img width="100%" alt="Week 8 environment" src="https://github.com/user-attachments/assets/2269c6b0-90de-4b6b-bc1f-e04eec108fa7" />
  <br>
  <strong>Figure 1 – Environment used for the recorded-signal analysis.</strong>
</p>

The recorded signals are useful because exactly the same samples can be analysed several times with different algorithms and detection criteria.

However, prerecorded signals do not demonstrate that the complete receiver can operate directly in a real RF environment.

For this reason, the second part of Week 8 used the ADALM-Pluto as the RF source of the receiver.

---

## 3. Complete Decoding Process

### 3.1 From RF Samples to MAC Frames

The detailed payload decoding operations were studied during Week 7.

In Week 8, the objective was to relate these operations to the **complete receiver chain** and verify that the different blocks can work together on real transmissions.

Our current GNU Radio receiver follows the processing chain below:

| Stage | GNU Radio block | Main operation |
|---|---|---|
| Frame detection | Autocorrelation + WiFi Sync Short | Detects the periodic Short Training Sequence |
| Fine synchronization | WiFi Sync Long | Refines synchronization using the Long Training Sequence |
| OFDM demodulation | Stream to Vector + FFT | Converts 64 time-domain samples into frequency-domain subcarriers |
| Equalization | WiFi Frame Equalizer | Performs channel equalization and phase correction |
| SIGNAL processing | WiFi Frame Equalizer / receiver metadata | Obtains the information required to decode the following DATA symbols |
| Payload decoding | WiFi Decode MAC | Performs the operations required to recover the PSDU |
| MAC interpretation | WiFi Parse MAC | Interprets frame type, subtype, addresses and information such as Beacon SSIDs |
| Packet inspection | Wireshark Connector | Exports decoded MAC frames for inspection |

The architecture described in the original reference paper is slightly different from the current GNU Radio implementation. In the paper, the SIGNAL field is processed by a separate block called `OFDM Decode Signal`.

In our current receiver flowgraph, the same information is handled as part of the processing that provides the frame encoding and length information to `WiFi Decode MAC`.

The fundamental role of the SIGNAL field remains the same: the receiver needs to know **how the following DATA field was transmitted before it can decode it correctly**.

This complete chain also explains why successful frame detection alone is not sufficient.

A high autocorrelation metric only indicates that the received signal contains a periodic structure compatible with the IEEE 802.11 Short Training Sequence.

To obtain an actual MAC frame, synchronization, FFT processing, equalization and payload decoding must also succeed.

---

### 3.2 The SIGNAL Field

After the Short and Long Training Sequences, an IEEE 802.11 OFDM frame contains the **SIGNAL field**.

The SIGNAL field contains **24 uncoded bits**:

- 4 RATE bits;
- 1 reserved bit;
- 12 LENGTH bits;
- 1 parity bit;
- 6 tail bits.

These 24 bits are convolutionally encoded with coding rate **1/2**, producing **48 coded bits**.

The 48 coded bits are BPSK-modulated and mapped onto the **48 DATA subcarriers**.

Therefore, the complete SIGNAL field occupies exactly **one OFDM symbol**.

The SIGNAL field is essential because it provides information about the following DATA field, in particular:

- the transmission rate;
- the payload length.

The receiver uses this information to determine how many OFDM symbols must be processed and which modulation and coding parameters must be used.

If the SIGNAL field cannot be decoded correctly, the receiver does not have the information required to correctly decode the rest of the frame.

---

### 3.3 Payload Decoding

Once the SIGNAL information has been successfully obtained, the receiver can process the DATA field.

The reference paper describes several successive operations.

#### Demodulation

`OFDM Decode MAC` receives vectors corresponding to the **48 DATA subcarriers** of an OFDM symbol.

The constellation points are converted into values representing the transmitted coded bits according to the modulation scheme.

The number of bits represented by each constellation point depends on the modulation:

| Modulation | Bits per constellation point |
|---|---:|
| BPSK | 1 |
| QPSK | 2 |
| 16-QAM | 4 |
| 64-QAM | 6 |

This means that the amount of coded information carried by one OFDM symbol depends directly on the selected modulation.

#### Deinterleaving

At the transmitter, the coded bits are interleaved before modulation.

Interleaving changes their order so that neighbouring coded bits are distributed over different positions in the OFDM symbol.

At the receiver, the inverse permutation must therefore be applied before convolutional decoding.

The exact deinterleaving process and its dependence on the modulation were studied experimentally during Week 7.

#### Depuncturing and Convolutional Decoding

IEEE 802.11 uses convolutional coding for error protection.

For some coding rates, puncturing removes selected coded bits before transmission.

At the receiver, the appropriate sequence must be reconstructed before convolutional decoding.

The decoder can then recover the information bits from the coded sequence.

#### Descrambling

The decoded bit stream is still scrambled.

The receiver must therefore apply the inverse scrambling operation.

The reference paper explains that the first seven bits of the SERVICE field are known to be zero before scrambling.

The receiver can use the corresponding received bits to determine the state required to descramble the remainder of the frame.

This mechanism was also reproduced experimentally during Week 7, where the original bit sequence was successfully recovered with zero errors in the controlled scrambling/descrambling experiment.

#### Output

After the decoding operations are complete, the PSDU is reconstructed and passed to the following GNU Radio blocks.

`WiFi Parse MAC` can then interpret the IEEE 802.11 MAC header and identify information such as:

- frame type;
- frame subtype;
- MAC addresses;
- sequence information;
- SSID for Beacon frames.

This final step connects the physical-layer receiver to information that can be interpreted at MAC level.

---

## 4. Offline Analysis of Recorded Wi-Fi Signals

### 4.1 Purpose of the Offline Analysis

Before performing the OTA experiment with the PlutoSDR, recorded signals were analysed in Python.

The objective was to determine whether the structure expected from IEEE 802.11 OFDM transmissions could be observed directly in the samples.

In particular, the analysis investigated:

- short-preamble periodicity;
- possible OFDM frame starts;
- Long Training Sequence periodicity;
- frame duration;
- separation between consecutive transmissions.

This analysis also illustrates an important limitation already observed during the first weeks:

**not every autocorrelation detection corresponds to a valid IEEE 802.11 frame.**

The offline analysis therefore progressively applied stricter conditions to distinguish simple autocorrelation detections from more convincing OFDM frame candidates.

---

### 4.2 Detection Method

The offline analysis followed these main steps:

1. Read the complex `fc32` recording at **20 MS/s**.
2. Compute the short-preamble autocorrelation using a delay of **16 samples** and a correlation window of **48 samples**.
3. Search for sufficiently long correlation plateaus.
4. Search for the **64-sample periodicity** associated with the Long Training Sequence.
5. Check whether a clear rising edge exists before the candidate transmission.
6. Measure the burst duration.
7. Compare the observed timing with the expected IEEE 802.11 OFDM frame structure.

The rising-edge condition was important because a high autocorrelation value can also occur while another transmission is already active.

Therefore, autocorrelation alone is useful for detecting possible frames, but additional conditions are necessary to obtain more reliable candidates.

---

### 4.3 Results on Capture 1

The main results obtained from the first recording were:

| Metric | Value |
|---|---:|
| File size | 1,600,000,000 bytes |
| Duration | 10.00 s |
| Format | fc32 |
| Maximum amplitude | 0.0938 |
| Mean power | 2.854 × 10^-4 |
| Estimated noise floor | approximately 1.25 × 10^-5 to 1.65 × 10^-5 |
| 4 µs blocks above threshold | 21.72 % |
| Autocorrelation plateau candidates | ~4,930 |
| Candidates starting from silence | 725 |
| Candidates also confirmed by the long preamble | **162** |

The difference between approximately **4,930 initial autocorrelation candidates** and **162 stricter candidates** is significant.

It demonstrates that the short-preamble metric is useful for detecting possible transmissions but is not sufficient by itself to guarantee that a complete valid OFDM frame is present.

The 162 detections should therefore be interpreted as a **lower bound obtained with strict detection criteria**, rather than as an exact number of IEEE 802.11 frames.

The different examples below help explain why these additional criteria were necessary.

---

### 4.4 Example of a Clean Candidate OFDM Frame

Figure 2 shows one of the clearest candidate IEEE 802.11 OFDM transmissions found in the recorded signal, around **676.868 ms**.

<p align="center">
  <img width="100%" alt="Clean candidate frame" src="https://github.com/user-attachments/assets/21d46cf7-dafb-4530-95cd-2c6e02204a45" />
  <br>
  <strong>Figure 2 – Example of a clean candidate OFDM frame detected in the recorded baseband signal.</strong>
</p>

The important information in this figure is the evolution of the received signal around the candidate frame.

Before the transmission, the received signal remains close to the estimated noise floor.

A clear transition is then visible when the transmission begins. The received power increases and remains significantly above the noise level during the burst.

At the end of the transmission, the signal returns close to the noise floor.

The observed evolution can therefore be summarized as:

`noise → beginning of transmission → active signal → end of transmission → noise`

This behaviour is consistent with an isolated wireless transmission.

The clear transition at the beginning is particularly useful.

During the offline analysis, many autocorrelation detections occurred while the channel was already active. Those detections could correspond to repeated patterns inside another transmission rather than to the beginning of a new IEEE 802.11 frame.

For this reason, the presence of a clear rising edge was used as an additional criterion when selecting candidate frames.

However, Figure 2 alone does **not** prove that the burst is a valid IEEE 802.11 frame.

It only shows that its temporal structure is compatible with one.

Final confirmation requires the synchronization and decoding stages of the complete receiver.

---

### 4.5 Two Candidate Frames Separated by a Short Interval

Another interesting situation was observed around **677.006 ms and 677.080 ms**.

In this case, two distinct transmissions appear close to each other.

<p align="center">
  <img width="100%" alt="Two candidate frames" src="https://github.com/user-attachments/assets/4ca352fc-2989-4910-8e39-bbfa6dbc7d95" />
  <br>
  <strong>Figure 3 – Two candidate transmissions observed close to each other in the recorded signal.</strong>
</p>

The first burst ends and the received signal briefly returns close to the noise floor before a second transmission begins.

A more detailed view of this region is shown below.

<p align="center">
  <img width="100%" alt="Candidate frame timing" src="https://github.com/user-attachments/assets/e2fe3c28-ad55-4710-b005-10e0de278e40" />
  <br>
  <strong>Figure 4 – Detailed view of the short interval between the two candidate transmissions.</strong>
</p>

The short separation between the two bursts is interesting because IEEE 802.11 uses short inter-frame timing for some exchanges.

In particular, the **Short Interframe Space (SIFS)** is used when a response must follow a previous frame with high priority.

For the 20 MS/s sample rate used in our project:

```text
16 µs × 20 MS/s = 320 samples
```

Therefore, a 16 µs SIFS corresponds to approximately **320 samples**.

The observed timing is compatible with the type of short separation that can occur between related IEEE 802.11 transmissions, for example between a DATA frame and an ACK.

However, the waveform alone does not provide enough information to identify the exact MAC frame types.

We therefore cannot conclude from Figures 3 and 4 alone that the two bursts are specifically DATA and ACK frames.

The figures provide **timing evidence**, while the exact MAC type requires successful decoding.

This distinction became particularly clear during the OTA experiment, where the complete receiver actually allowed us to identify decoded frames as Beacon, ACK, RTS and Block ACK frames.

The offline analysis therefore provides useful physical-layer observations, while the complete GNU Radio receiver provides MAC-layer confirmation.

---

### 4.6 Example of a Rejected Candidate

Not every autocorrelation detection corresponded to a convincing IEEE 802.11 OFDM frame.

Figure 5 shows an example of a much longer burst, with a duration of approximately **811 µs**, observed around 28.685 ms.

<p align="center">
  <img width="100%" alt="Rejected long burst" src="https://github.com/user-attachments/assets/fd375b61-9a04-4f8e-ba3d-a4227a0ab55d" />
  <br>
  <strong>Figure 5 – Example of a long burst rejected by the stricter OFDM-frame detection criteria.</strong>
</p>

Unlike the clean candidate shown in Figure 2, the signal is already active before the detected position.

There is no clear transition from the noise floor to the beginning of a new transmission.

This is important because the short-preamble detector is based on periodicity.

A high autocorrelation value indicates that a repeated structure is present, but it does **not automatically mean that the receiver has found the beginning of a valid IEEE 802.11 frame**.

The detection may occur inside an already active transmission or on a signal that does not satisfy the remaining IEEE 802.11 synchronization conditions.

For this reason, this candidate was rejected by the stricter offline analysis.

This example illustrates why the complete receiver requires several successive stages:

`Short-preamble detection → Long Training Sequence synchronization → FFT → SIGNAL processing → payload decoding`

A candidate that passes only the first stage cannot yet be considered a successfully decoded Wi-Fi frame.

This also helps explain the progressive reduction observed in the offline statistics:

```text
Autocorrelation plateau candidates:        ~4930
Candidates starting from silence:            725
Candidates confirmed by stricter criteria:   162
```

Each additional condition removes detections that do not sufficiently match the expected IEEE 802.11 OFDM structure.

---

### 4.7 Frame Duration and the SIGNAL Field

The duration of an IEEE 802.11a/g OFDM frame can be expressed as:

```text
T = 16 µs + 4 µs + 4 µs × N_SYM
```

or equivalently:

```text
T = 20 µs + 4 µs × N_SYM
```

where:

- 16 µs corresponds to the preamble;
- 4 µs corresponds to the SIGNAL OFDM symbol;
- each DATA OFDM symbol lasts 4 µs;
- `N_SYM` is the number of DATA OFDM symbols.

The number of DATA symbols is:

```text
N_SYM = ceil((16 + 8L + 6) / N_DBPS)
```

where:

- `L` is the PSDU length in bytes;
- `N_DBPS` is the number of DATA bits per OFDM symbol.

The standard values are:

| Rate | Modulation and coding | N_DBPS |
|---:|---|---:|
| 6 Mbps | BPSK 1/2 | 24 |
| 9 Mbps | BPSK 3/4 | 36 |
| 12 Mbps | QPSK 1/2 | 48 |
| 18 Mbps | QPSK 3/4 | 72 |
| 24 Mbps | 16-QAM 1/2 | 96 |
| 36 Mbps | 16-QAM 3/4 | 144 |
| 48 Mbps | 64-QAM 2/3 | 192 |
| 54 Mbps | 64-QAM 3/4 | 216 |

For example, for a 100-byte payload transmitted at 36 Mbps:

```text
N_SYM = ceil((16 + 8×100 + 6) / 144)
      = ceil(822 / 144)
      = 6
```

Therefore:

```text
T = 20 µs + 4 µs × 6
  = 44 µs
```

This calculation is useful for interpreting the recorded waveforms.

However, **frame duration alone cannot uniquely determine the transmission rate**.

Several combinations of RATE and LENGTH can produce the same number of OFDM symbols.

The SIGNAL field is therefore required to determine the actual transmission parameters.

---

### 4.8 Worked Example with 13 DATA Symbols

Suppose that a burst duration of **72 µs** is measured.

Using the frame-duration equation:

```text
N_SYM = (72 - 20) / 4
      = 13
```

Therefore, the frame contains **13 DATA OFDM symbols**.

However, this information alone does not determine the transmission rate.

Depending on the modulation and coding scheme, several PSDU lengths are compatible with 13 OFDM symbols:

| Rate | N_DBPS | Compatible PSDU length |
|---:|---:|---:|
| 6 Mbps | 24 | 34–36 bytes |
| 9 Mbps | 36 | 52–55 bytes |
| 12 Mbps | 48 | 70–75 bytes |
| 18 Mbps | 72 | 106–114 bytes |
| 24 Mbps | 96 | 142–153 bytes |
| 36 Mbps | 144 | 214–231 bytes |
| 48 Mbps | 192 | 286–309 bytes |
| 54 Mbps | 216 | 322–348 bytes |

This illustrates an important point:

**frame duration alone does not identify the transmission rate.**

Timing can reduce the possible combinations, but the decoded SIGNAL information provides the actual RATE and LENGTH required by the receiver.

---

## 5. Real Over-the-Air Reception with ADALM-Pluto

The most important Week 8 experiment was the transition from recorded samples to a **real RF source**.

The File Source used during the previous experiments was replaced by an **ADALM-Pluto SDR Source**.

The receiver was configured as follows:

| Parameter | Value |
|---|---:|
| Center frequency | **5.18 GHz** |
| Sample rate | **20 MS/s** |
| RF bandwidth | **20 MHz** |
| Sync Short threshold | **0.56** |
| Correlation window | **48 samples** |
| Minimum plateau | **2** |
| Sync Long length | **320 samples** |

The complete processing chain became:

`ADALM-Pluto → Frame Detection → WiFi Sync Short → WiFi Sync Long → Stream to Vector → FFT → WiFi Frame Equalizer → WiFi Decode MAC → WiFi Parse MAC → Wireshark Connector`

This configuration allowed the same synchronization and decoding stages studied during the previous weeks to operate directly on samples acquired from the RF environment.

---

### 5.1 Final OTA Receiver Flowgraph

<p align="center">
  <img width="100%" alt="Final GNU Radio OTA receiver" src="https://github.com/user-attachments/assets/dae93bff-9c9c-4351-99e2-7d625f675a06" />
  <br>
  <strong>Figure 6 – Final GNU Radio receiver used for over-the-air reception with the ADALM-Pluto.</strong>
</p>

The main difference compared with the previous recorded-signal experiments is the source of the samples.

Instead of reading samples from a binary file, the samples now come directly from the PlutoSDR.

The remaining receiver chain is still responsible for:

- frame detection;
- synchronization;
- FFT processing;
- equalization;
- payload decoding;
- MAC parsing.

This provides an **end-to-end test of the complete receiver**.

If one of these stages fails, no valid MAC information will appear at the output.

Successfully recovering a valid Beacon and its SSID therefore represents a much stronger validation than observing only an autocorrelation peak.

---

### 5.2 Successful Decoding of a Real Access Point

The receiver was run at **5.18 GHz** and successfully decoded real IEEE 802.11 frames transmitted by nearby devices.

One particularly clear result was:

```text
REAL OTA FRAME - 5.18 GHz
new mac frame  (length 406)
Subtype: Beacon
SSID: Vodafone-AC73F7
```

<p align="center">
  <img width="70%" alt="Real OTA Beacon decoding" src="https://github.com/user-attachments/assets/22fbbdc6-291c-4f66-b534-a2b668a54b14" />
  <br>
  <strong>Figure 7 – Successful OTA decoding of a Beacon frame at 5.18 GHz. The receiver extracted the SSID Vodafone-AC73F7.</strong>
</p>

This result demonstrates successful operation of the **complete receiver**, not only frame detection.

For the SSID to appear correctly, the received signal must successfully pass through the complete processing chain:

`RF reception → frame detection → synchronization → FFT → channel equalization → PHY decoding → MAC parsing`

The recovered SSID therefore provides direct evidence that meaningful information transmitted by a real access point reached the MAC layer correctly.

It also directly answers the main Week 8 experimental question:

**Yes, the receiver can receive and decode frames from a real Wi-Fi access point.**

---

### 5.3 Inspection of Decoded Frames in Wireshark

The output of `WiFi Parse MAC` was connected to a `Wireshark Connector`.

The decoded MAC frames were exported in PCAP format and inspected in Wireshark.

<p align="center">
  <img width="100%" alt="Decoded frames in Wireshark" src="https://github.com/user-attachments/assets/528d9e82-114e-4374-9fcb-f752a41df02f" />
  <br>
  <strong>Figure 8 – IEEE 802.11 frames decoded by GNU Radio and inspected in Wireshark.</strong>
</p>

The capture contained several IEEE 802.11 frame types, including:

- Beacon frames;
- Acknowledgement frames;
- Request-to-Send (RTS) frames;
- Block ACK frames.

Beacon frames containing the SSID `Vodafone-AC73F7` were clearly visible.

This is an important difference compared with the offline waveform analysis.

In the offline analysis, a burst could only be classified as a **candidate OFDM transmission** based on its timing and signal structure.

Here, the complete receiver reconstructs valid MAC frames whose fields can be interpreted by a standard network-analysis application.

Therefore, the Wireshark capture provides additional confirmation that the complete receiver is producing interpretable IEEE 802.11 MAC frames.

For this Week 8 experiment, the decoded frames were written to the PCAP output and then inspected in Wireshark. A live Wireshark display can be considered separately for the final demonstration.

---

## 6. Influence of the ADALM-Pluto RX Gain

Once OTA reception was working, the influence of a physical receiver parameter was investigated: the **ADALM-Pluto RX gain**.

This experiment is different from digitally multiplying a prerecorded signal.

Changing the Pluto RX gain modifies the actual RF receive gain before the samples are processed by the GNU Radio receiver.

---

### 6.1 Experimental Protocol

To make the comparison meaningful, the main receiver parameters were kept constant:

- center frequency: **5.18 GHz**;
- sample rate: **20 MS/s**;
- Sync Short threshold: **0.56**;
- correlation window: **48 samples**;
- same receiver flowgraph;
- same Pluto position;
- same access point.

Only the Pluto RX gain was modified.

The tested gain values were:

```text
0, 10, 20, 30, 40, 50 and 60 dB
```

Each configuration was measured for exactly **30 seconds**.

Using the same measurement duration was important because Wi-Fi traffic changes continuously.

Measurements performed over different durations would therefore not provide a fair comparison.

---

### 6.2 Choice of the Performance Metric

Two values were extracted from each PCAP capture:

1. the total number of decoded frames;
2. the number of Beacon frames transmitted by `Vodafone-AC73F7`.

The second value was selected as the main comparison metric.

The total number of decoded frames depends strongly on the instantaneous activity of every nearby Wi-Fi device.

For example, one 30-second period may contain considerably more traffic than another even if the receiver configuration has not improved.

Following the **same frame type from the same access point** provides a more consistent comparison.

For this reason, the number of Vodafone Beacon frames is used as the main result of the gain experiment.

---

### 6.3 RX Gain Results

| RX Gain | All decoded frames | Vodafone Beacons / 30 s |
|---:|---:|---:|
| 0 dB | 162 | 0 |
| 10 dB | 21 | 2 |
| 20 dB | 2572 | 41 |
| 30 dB | 1010 | 47 |
| 40 dB | 984 | **48** |
| 50 dB | 107 | 41 |
| 60 dB | 51 | 37 |

<p align="center">
  <img width="85%" alt="Influence of Pluto RX gain" src="https://github.com/user-attachments/assets/9805ec90-1b57-4a54-b4f2-d6c331ecf837" />
  <br>
  <strong>Figure 9 – Number of successfully decoded Vodafone-AC73F7 Beacon frames as a function of the ADALM-Pluto RX gain. Each measurement lasted 30 seconds.</strong>
</p>

The effect of the RF gain is clearly visible.

At **0 dB**, no Beacon from the selected access point was successfully decoded.

At **10 dB**, only two Vodafone Beacons were decoded.

Increasing the gain to **20 dB** produced a large improvement, with 41 decoded Beacons.

The results remained high around 30–40 dB:

```text
30 dB → 47 Beacons
40 dB → 48 Beacons
```

The highest measured value in this experiment was therefore obtained at **40 dB**, with 48 Vodafone Beacons decoded in 30 seconds.

However, increasing the gain further did not improve the result:

```text
50 dB → 41 Beacons
60 dB → 37 Beacons
```

The experiment therefore shows that increasing RF gain does **not necessarily produce a continuous improvement** in successful decoding.

Under our experimental conditions, the best measured region was approximately **30–40 dB**.

This does not mean that 40 dB is a universal optimum.

The appropriate gain depends on the received signal strength, the position of the receiver, interference and the RF environment.

---

## 7. Additional OTA Validation of the Correlation Window

### 7.1 Relation with the Previous Window Study

The influence of the correlation window `window_size` was already introduced earlier in the project when studying the frame-detection metric.

The window determines how many samples are used when evaluating the repeated short-preamble structure.

In Week 8, we revisited this parameter for a different purpose.

Instead of looking only at the detector metric, we tested different window sizes with the **complete OTA receiver using the ADALM-Pluto**.

The objective was therefore to observe whether the choice of correlation window affects the final number of successfully decoded MAC frames.

This experiment complements the earlier study rather than replacing it.

Our reference value throughout most of the project was:

```text
window_size = 48 samples
```

---

### 7.2 Role of the Correlation Window

At the 20 MS/s sample rate used by the receiver, the IEEE 802.11 Short Training Sequence presents a periodic structure corresponding to a delay of **16 samples**.

The frame detector compares the received signal with a delayed version of itself and evaluates this periodicity over a finite window.

The value of `window_size` therefore controls the number of samples contributing to the correlation estimate.

If the window is too short, fewer samples contribute to the metric and detection can become less robust.

Using a larger window averages the correlation over more samples.

However, increasing the window indefinitely does not necessarily improve the complete receiver.

The detector must still provide useful timing information to the following synchronization stages.

For this reason, the most relevant metric in this OTA experiment is not simply the autocorrelation value, but the number of frames that are **successfully decoded after passing through the complete receiver**.

---

### 7.3 Experimental Protocol

To isolate the influence of `window_size`, the other important parameters were kept constant:

- center frequency: **5.18 GHz**;
- Pluto RX gain: **40 dB**;
- sample rate: **20 MS/s**;
- Sync Short threshold: **0.56**;
- minimum plateau: **2**;
- same receiver flowgraph;
- same access point;
- same Pluto position;
- measurement duration: **30 seconds per configuration**.

The tested window sizes were:

```text
16, 32, 48, 64 and 80 samples
```

As in the gain experiment, the number of decoded `Vodafone-AC73F7` Beacon frames was used as the main comparison metric.

---

### 7.4 Window Size Results

| Window size | All decoded frames | Vodafone Beacons / 30 s |
|---:|---:|---:|
| 16 | 0 | 0 |
| 32 | 1018 | 44 |
| 48 | 970 | **52** |
| 64 | 1220 | 36 |
| 80 | 1396 | 48 |

The result for **16 samples** is particularly clear.

No frames were successfully decoded during the 30-second acquisition.

In our OTA configuration, this window was therefore not sufficient to obtain successful end-to-end decoding.

Increasing the window to **32 samples** strongly improved the result, with 44 Vodafone Beacons decoded.

The highest number of Beacons from the selected access point was obtained with:

```text
window_size = 48 samples
```

with **52 successfully decoded Vodafone Beacons in 30 seconds**.

This is particularly interesting because 48 samples is also the reference value that had been used throughout most of the project.

At **64 samples**, the number decreased to 36 Beacons.

At **80 samples**, 48 Beacons were decoded.

The experiment therefore does not show that increasing the window continuously improves performance.

Instead, it confirms that the correlation window represents a trade-off.

Among the tested values and under our experimental conditions, **48 samples produced the highest Vodafone Beacon count**.

The total number of decoded frames should again be interpreted carefully.

For example:

```text
window 48 → 970 total frames, 52 Vodafone Beacons
window 80 → 1396 total frames, 48 Vodafone Beacons
```

If only the total number of frames were considered, window 80 could appear better.

However, the total frame count also depends on the activity of all surrounding devices.

Using the same Beacon source gives a more controlled comparison.

---

### 7.5 Interpretation of the Window Experiment

The earlier window study and the Week 8 OTA experiment examine the same parameter at two different levels.

| Earlier window study | Week 8 OTA validation |
|---|---|
| Focus on frame detection | Focus on complete receiver |
| Study the autocorrelation behaviour | Study successfully decoded MAC frames |
| Understand the role of the window | Evaluate its practical impact |
| Detection-level analysis | End-to-end OTA validation |

The OTA experiment therefore provides an additional practical validation of the correlation-window parameter.

It shows that a parameter chosen at the frame-detection stage can influence whether a transmission successfully reaches the final MAC decoding stage.

---

## 8. Interoperability

### 8.1 Interoperability in the Reference Paper

The project guide asks us to read the interoperability part of the reference paper.

The supplied paper numbers this part **Section 3 – Interoperability**, although the course guide refers to it as Section 8.

The objective of the interoperability experiments in the paper is to verify that the GNU Radio OFDM receiver can process frames transmitted by **real IEEE 802.11 devices**, rather than only artificial test signals.

The authors used an Ettus USRP N210 with an XCVR2450 RF front-end.

For IEEE 802.11g operating in pure OFDM mode, they report receiving several kinds of frames, including:

- management frames such as Beacons;
- data frames;
- control frames such as RTS.

The receiver was also tested with **IEEE 802.11a at 5 GHz and 20 MHz bandwidth**.

The authors report that the captured radio packets could also be decoded in this configuration.

The historical implementation described in the 2013 paper supported BPSK and QPSK with coding rates 1/2 and 3/4, and the authors verified the four corresponding encoding schemes.

The paper also reports that the receiver could process a 20 MS/s input without input-buffer overruns during these tests.

One limitation mentioned in the paper concerns frame detection: because the implementation forwarded a fixed number of samples after a detection, some CTS frames could be missed while the receiver was still synchronized to the preceding RTS.

The interoperability experiments therefore demonstrate both the practical operation of the receiver and some of the limitations of the implementation described in the paper.

---

### 8.2 Comparison with Our OTA Experiment

Our Week 8 experiment follows the same general objective.

Instead of an Ettus USRP N210, our receiver uses an **ADALM-Pluto SDR** as the RF front-end.

Our receiver was configured with:

- center frequency: **5.18 GHz**;
- RF bandwidth: **20 MHz**;
- sample rate: **20 MS/s**.

The complete GNU Radio processing chain successfully decoded real transmissions from nearby Wi-Fi devices.

The decoded frames observed in Wireshark included:

- Beacon frames;
- ACK frames;
- RTS frames;
- Block ACK frames.

In addition, the SSID `Vodafone-AC73F7` was successfully recovered from a real Beacon frame.

This result provides experimental evidence that our complete receiver can operate with real Wi-Fi transmissions and not only with prerecorded samples.

The experiment therefore reproduces the main objective of the interoperability tests described in the reference paper:

**demonstrating that the SDR receiver can decode transmissions produced by real IEEE 802.11 devices.**

---

## 9. Offline Analysis vs. Real OTA Decoding

The two approaches used during Week 8 provide complementary information.

| Offline recorded-signal analysis | Real OTA experiment |
|---|---|
| Allows detailed waveform inspection | Tests the complete receiver |
| Studies autocorrelation and timing | Uses a real RF front-end |
| Identifies candidate OFDM bursts | Produces decoded MAC frames |
| Measures burst duration | Extracts frame type and SSID |
| Useful for understanding the PHY | Validates end-to-end operation |
| Can be repeated on identical samples | Tests realistic RF conditions |
| Does not by itself prove MAC decoding | Demonstrates successful MAC decoding |

The offline analysis helps us understand **why a particular region of the signal may correspond to an OFDM frame**.

The OTA experiment answers a different and more practical question:

**Can the complete receiver actually decode a real transmission?**

In our experiment, the answer is yes.

The successful extraction of valid MAC information and an access-point SSID provides much stronger validation than observing only an autocorrelation peak or an RF burst.

---

## 10. Main Week 8 Results

The main results obtained during Week 8 can be summarized as follows:

| Experiment | Main result |
|---|---|
| Offline capture analysis | 162 strict OFDM candidates identified |
| Real OTA reception | Successful reception at 5.18 GHz |
| Real access point | `Vodafone-AC73F7` successfully detected and decoded |
| MAC decoding | Beacon, ACK, RTS and Block ACK frames observed |
| Wireshark inspection | Decoded frames successfully exported to PCAP |
| RX gain variation | Best measured region around 30–40 dB |
| RX gain maximum | 48 Vodafone Beacons / 30 s at 40 dB |
| Window variation | Best tested value: 48 samples |
| Window result | 52 Vodafone Beacons / 30 s at `window_size = 48` |

These results show that the complete receiver works beyond the individual blocks studied during the previous weeks.

They also provide experimental results for two important receiver parameters: the RF receive gain and the frame-detection correlation window.

---

## 11. Conclusions

Week 8 completed the transition from studying individual receiver operations to validating the **complete IEEE 802.11 OFDM receiver**.

The first part of the work used recorded baseband signals to study candidate OFDM frames in detail.

This analysis allowed us to investigate frame timing, preamble detection and the relationship between burst duration and the SIGNAL information.

It also demonstrated an important limitation of the frame detector: a high autocorrelation value alone is not sufficient to prove that a complete valid IEEE 802.11 frame has been received.

This was clearly visible when comparing the approximately **4,930 initial autocorrelation candidates** with the **162 candidates** that also satisfied the stricter detection criteria.

The main validation was then performed over the air using an **ADALM-Pluto SDR**.

At **5.18 GHz and 20 MS/s**, the complete GNU Radio receiver successfully decoded real IEEE 802.11 frames.

A Beacon frame from the `Vodafone-AC73F7` access point was decoded up to the MAC layer, including its frame subtype and SSID.

The decoded frames were also exported in PCAP format and inspected in Wireshark.

Several different MAC frame types were observed, including Beacon, ACK, RTS and Block ACK frames.

This confirms successful operation of the complete processing chain:

`RF reception → frame detection → synchronization → FFT → channel equalization → payload decoding → MAC parsing → packet inspection`

Two receiver parameters were also evaluated in the real OTA configuration.

The ADALM-Pluto RX gain experiment showed that very low gain values did not allow reliable decoding of the selected access point, while the best measured performance was obtained around **30–40 dB**.

The highest Vodafone Beacon count in this experiment was **48 Beacons in 30 seconds at 40 dB**.

The additional correlation-window experiment showed that the `window_size` parameter also has an important practical influence on end-to-end decoding.

A window of **16 samples produced no successfully decoded frames** during the measurement, while **48 samples produced the highest number of Vodafone Beacons among the tested values: 52 in 30 seconds**.

These experiments also show that receiver parameters cannot simply be increased to continuously improve performance.

Both the RF gain and the correlation window exhibit useful operating regions that depend on the receiver configuration and RF environment.

Finally, the OTA results reproduce the main objective of the interoperability experiments described in the reference paper: demonstrating that an SDR-based OFDM receiver can successfully decode frames transmitted by **real IEEE 802.11 devices**.

Week 8 therefore validates both our understanding of the receiver architecture and the practical operation of the complete implementation.

---

## 12. References

1. B. Bloessl, M. Segata, C. Sommer and F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, SRIF 2013.
2. IEEE 802.11 standard – OFDM physical layer.
3. Ana Aguiar, *Digital Communications – SDR Project – Guide to Work through the 802.11a Receiver Article*.
4. `gr-ieee802-11` GNU Radio receiver implementation.