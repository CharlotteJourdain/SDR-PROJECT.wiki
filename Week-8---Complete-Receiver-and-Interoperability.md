# Week 8 – Complete IEEE 802.11 OFDM Receiver and Interoperability

## 1. Objectives

During the previous weeks, the different stages of the IEEE 802.11 OFDM receiver were studied separately: frame detection, synchronization, symbol alignment, phase correction, channel equalization and payload decoding.

The objective of Week 8 was to bring these different elements together and validate the **complete receiver**.

According to the project guide, the main objectives of this week were to:

1. Complete our understanding of the decoding process described in Section 2.8 of the reference paper.
2. Test the complete IEEE 802.11 receiver with a **real Wi-Fi access point**.
3. Verify that real over-the-air frames can be detected and decoded.
4. Observe and identify the received IEEE 802.11 MAC frames.
5. Study the interoperability experiments presented in the reference paper and compare them with our own receiver.

Two complementary approaches were used.

First, previously recorded baseband captures were analysed offline. This allowed us to study frame timing and identify candidate OFDM transmissions in a controlled and repeatable way.

Then, an **ADALM-Pluto SDR** was connected directly to the GNU Radio receiver. The receiver was tuned to **5.18 GHz**, allowing us to test the complete processing chain with real over-the-air Wi-Fi transmissions.

The second experiment was particularly important because it moved the project from the analysis of prerecorded samples to a complete RF receiver operating on real signals.

---

## 2. Experimental Environment

The Week 8 experiments used:

- GNU Radio Companion;
- the `gr-ieee802-11` receiver blocks;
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

The recorded signals are useful because exactly the same samples can be analysed several times with different algorithms.

However, prerecorded signals do not demonstrate that the complete receiver can operate directly in a real RF environment. For this reason, the second part of Week 8 used the ADALM-Pluto as the RF source of the receiver.

---

## 3. Complete Decoding Process

### 3.1 From RF Samples to MAC Frames

The detailed payload decoding operations were studied during Week 7. In Week 8, the objective was to understand how these operations fit into the **complete receiver chain**.

The processing performed by our receiver can be summarized as follows:

| Stage | GNU Radio block | Main operation |
|---|---|---|
| Frame detection | Autocorrelation + WiFi Sync Short | Detects the periodic Short Training Sequence |
| Fine synchronization | WiFi Sync Long | Refines timing and corrects frequency offset |
| OFDM demodulation | Stream to Vector + FFT | Converts 64 time-domain samples into frequency-domain subcarriers |
| Equalization | WiFi Frame Equalizer | Corrects channel and phase effects and extracts the DATA carriers |
| SIGNAL decoding | WiFi Frame Equalizer | Recovers RATE and LENGTH information |
| Payload decoding | WiFi Decode MAC | Deinterleaving, convolutional decoding, depuncturing and descrambling |
| MAC interpretation | WiFi Parse MAC | Interprets frame type, subtype, addresses and information fields |
| Packet inspection | Wireshark Connector | Exports decoded frames for inspection |

This complete chain also explains why successful frame detection alone is not sufficient.

A high autocorrelation metric only indicates that the received signal contains a periodic structure compatible with the IEEE 802.11 Short Training Sequence. To obtain an actual MAC frame, synchronization, FFT processing, equalization and decoding must also succeed.

---

### 3.2 The SIGNAL Field

After the Short and Long Training Sequences, an IEEE 802.11 OFDM frame contains the **SIGNAL field**.

The SIGNAL field contains **24 uncoded bits**:

- 4 RATE bits;
- 1 reserved bit;
- 12 LENGTH bits;
- 1 parity bit;
- 6 tail bits.

These 24 bits are convolutionally encoded with coding rate **1/2**, producing:

$$
24 \times 2 = 48
$$

coded bits.

The 48 coded bits are BPSK-modulated and mapped onto the **48 DATA subcarriers**. Therefore, the complete SIGNAL field occupies exactly **one OFDM symbol**.

The SIGNAL field is essential because the receiver cannot correctly decode the following DATA field without knowing how it was transmitted.

In particular, it provides:

- the transmission rate;
- the payload length.

These values determine the modulation, coding parameters and number of OFDM symbols that must be processed.

---

### 3.3 Payload Decoding

Once the SIGNAL field has been successfully decoded, the receiver can process the DATA field.

Several operations are required.

#### Demapping

The equalized constellation points are converted into coded bits according to the modulation used by the transmitter.

The number of bits represented by each constellation point depends on the modulation:

| Modulation | Bits per constellation point |
|---|---:|
| BPSK | 1 |
| QPSK | 2 |
| 16-QAM | 4 |
| 64-QAM | 6 |

The receiver processes the **48 DATA subcarriers** of each OFDM symbol.

#### Deinterleaving

At the transmitter, coded bits are interleaved before modulation.

This changes their order so that consecutive coded bits are distributed across different positions in the OFDM symbol. The receiver must apply the inverse permutation before convolutional decoding.

The exact deinterleaving operation and its implementation were studied in detail during Week 7.

#### Depuncturing and Viterbi Decoding

Depending on the selected coding rate, some coded bits may have been removed by puncturing.

The receiver first reconstructs the corresponding sequence and then applies Viterbi decoding to recover the information bits from the convolutionally encoded sequence.

#### Descrambling

The decoded bit stream is still scrambled.

The receiver reconstructs the scrambler state using the known zero bits contained at the beginning of the SERVICE field. It can then apply the corresponding descrambling sequence to recover the original payload.

Finally, the PSDU is reconstructed and can be passed to the MAC processing blocks.

---

## 4. Offline Analysis of Recorded Wi-Fi Signals

### 4.1 Purpose of the Offline Analysis

Before performing the live RF experiment, the recorded signals were analysed in Python.

The objective was to determine whether the structure predicted by the IEEE 802.11 OFDM specification could be observed directly in the samples.

In particular, we investigated:

- short-preamble periodicity;
- possible OFDM frame starts;
- Long Training Sequence periodicity;
- frame duration;
- separation between consecutive transmissions.

This analysis also helped illustrate an important limitation already observed during the first weeks:

**not every autocorrelation detection corresponds to a valid IEEE 802.11 frame.**

---

### 4.2 Detection Method

The offline analysis followed these steps:

1. Read the complex `fc32` samples at **20 MS/s**.
2. Compute the short-preamble autocorrelation using:
   - delay = 16 samples;
   - window = 48 samples.
3. Search for sufficiently long correlation plateaus.
4. Search for the **64-sample periodicity** associated with the Long Training Sequence.
5. Check whether a clear rising edge exists before the candidate frame.
6. Estimate the burst duration.
7. Relate the measured duration to the expected IEEE 802.11 OFDM symbol structure.

The rising-edge condition was useful because a high autocorrelation value can also occur inside a longer active transmission.

Combining several criteria therefore gives a more reliable indication than using the short-preamble correlation alone.

---

### 4.3 Results on Capture 1

The main results obtained from the first recording were:

| Metric | Value |
|---|---:|
| File size | 1,600,000,000 bytes |
| Duration | 10.00 s |
| Format | fc32 |
| Maximum amplitude | 0.0938 |
| Mean power | $2.854\times10^{-4}$ |
| Estimated noise floor | approximately $1.25\times10^{-5}$ to $1.65\times10^{-5}$ |
| 4 µs blocks above threshold | 21.72 % |
| Autocorrelation plateau candidates | ~4,930 |
| Candidates starting from silence | 725 |
| Candidates also confirmed by the long preamble | **162** |

The large difference between approximately 4,930 autocorrelation candidates and 162 stricter candidates is significant.

It demonstrates that the short-preamble metric is useful for detecting possible transmissions but is not sufficient by itself to guarantee that a complete valid OFDM frame is present.

The 162 candidates should therefore be considered a **lower bound obtained with strict criteria**, rather than an exact number of IEEE 802.11 frames.

---

### 4.4 Example of a Clean Candidate OFDM Frame

Figure 2 shows one of the clearest candidate IEEE 802.11 OFDM transmissions found in the recorded signal, around **676.868 ms**.

<p align="center">
  <img width="100%" alt="Clean candidate frame" src="https://github.com/user-attachments/assets/21d46cf7-dafb-4530-95cd-2c6e02204a45" />
  <br>
  <strong>Figure 2 – Example of a clean candidate OFDM frame detected in the recorded baseband signal.</strong>
</p>

The annotations inside this figure were produced during the initial offline analysis. The important information is the evolution of the received signal around the candidate frame.

Before the transmission, the signal remains close to the estimated noise floor. A clear transition then appears when the transmission starts, followed by a region with significantly higher received power. At the end of the burst, the signal returns close to the noise level.

This behaviour is consistent with an isolated wireless transmission:

**noise → beginning of transmission → active signal → end of transmission → noise**

The clear transition at the beginning is particularly useful.

During the offline analysis, many autocorrelation detections occurred while the channel was already active. Those detections could correspond to repeated patterns inside another transmission rather than to the beginning of a new IEEE 802.11 frame.

For this reason, the presence of a clear rising edge was used as an additional criterion when selecting candidate frames.

However, Figure 2 alone does not prove that the burst is a valid IEEE 802.11 frame. It only shows that its temporal structure is compatible with one.

Final confirmation requires the synchronization and decoding stages of the complete receiver.

---

### 4.5 Two Candidate Frames Separated by a Short Inter-Frame Interval

A second interesting situation was observed around **677.006 ms and 677.080 ms**.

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

At 20 MS/s, a SIFS of approximately 16 µs corresponds to:

$$
16\,\mu s \times 20\,\text{MS/s} = 320 \text{ samples}
$$

The observed timing is therefore compatible with the type of short separation that can occur between related IEEE 802.11 transmissions, for example between a DATA frame and its ACK.

Nevertheless, we cannot conclude from these plots alone that the two bursts are specifically DATA and ACK frames.

The figures only show their timing and received power. Their exact MAC type can only be determined after successful decoding.

This distinction is important because, later in the OTA experiment, the complete receiver actually allowed us to identify decoded frames as **Beacon, ACK, RTS and Block ACK** frames.

The offline analysis therefore provides useful physical-layer evidence, while the complete GNU Radio receiver provides MAC-layer confirmation.

---

### 4.6 Example of a Rejected Candidate

Not every autocorrelation detection corresponded to a convincing IEEE 802.11 OFDM frame.

Figure 5 shows an example of a much longer burst, with a duration of approximately **811 µs**, observed around 28.685 ms.

<p align="center">
  <img width="100%" alt="Rejected long burst" src="https://github.com/user-attachments/assets/fd375b61-9a04-4f8e-ba3d-a4227a0ab55d" />
  <br>
  <strong>Figure 5 – Example of a long burst rejected by the stricter OFDM-frame detection criteria.</strong>
</p>

Unlike the clean candidate shown in Figure 2, the signal is already active before the detected position. There is no clear transition from the noise floor to the beginning of a new transmission.

This is important because the short-preamble detector is based on periodicity.

A high autocorrelation value indicates that a repeated structure is present, but it does **not automatically mean that the receiver has found the beginning of a valid IEEE 802.11 frame**.

The detection may occur:

- inside an already active transmission;
- on another periodic wireless signal;
- because of interference;
- or on a signal that does not satisfy the remaining IEEE 802.11 synchronization conditions.

For this reason, this candidate was rejected by the stricter offline analysis.

This example illustrates why the complete receiver requires several successive validation stages:

**Short-preamble detection → Long Training Sequence synchronization → FFT → SIGNAL decoding → payload decoding**

A candidate that passes only the first stage cannot yet be considered a successfully decoded Wi-Fi frame.

This also explains the difference observed in our offline statistics:

- approximately **4,930** autocorrelation plateau candidates;
- **725** candidates beginning from a low-power region;
- only **162** candidates also satisfying the stricter long-preamble criteria.

The progressive reduction is expected because each additional condition removes detections that do not sufficiently match the expected IEEE 802.11 OFDM structure.

---

### 4.7 Frame Duration and the SIGNAL Field

The duration of an IEEE 802.11a/g OFDM frame can be written as:

$$
T = 16\,\mu s + 4\,\mu s + 4\,\mu s \times N_{SYM}
$$

where:

- 16 µs corresponds to the preamble;
- 4 µs corresponds to the SIGNAL OFDM symbol;
- each DATA OFDM symbol lasts 4 µs.

The number of DATA symbols is:

$$
N_{SYM} =
\left\lceil
\frac{16 + 8L + 6}{N_{DBPS}}
\right\rceil
$$

where:

- $L$ is the PSDU length in bytes;
- $N_{DBPS}$ is the number of DATA bits per OFDM symbol.

The standard values are:

| Rate | Modulation and coding | $N_{DBPS}$ |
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

$$
N_{SYM}
=
\left\lceil
\frac{16+8(100)+6}{144}
\right\rceil
=
6
$$

and therefore:

$$
T = 20 + 4(6)=44\,\mu s
$$

This calculation is useful for interpreting the recorded waveforms.

However, **frame duration alone cannot uniquely determine the transmission rate**. Several combinations of RATE and LENGTH can produce the same number of OFDM symbols.

The SIGNAL field is therefore required to determine the actual transmission parameters.

---

### 4.8 Worked Example: $N_{SYM}=13$

Suppose that a burst duration of **72 µs** is measured.

Using the frame-duration equation:

$$
N_{SYM}=\frac{72-20}{4}=13
$$

Therefore, the frame contains 13 DATA OFDM symbols.

However, this information alone does not determine the transmission rate.

Depending on the modulation and coding scheme, several payload lengths are compatible with 13 OFDM symbols:

| Rate | $N_{DBPS}$ | Compatible length (bytes) |
|---:|---:|---:|
| 6 Mbps | 24 | 34–36 |
| 9 Mbps | 36 | 52–55 |
| 12 Mbps | 48 | 70–75 |
| 18 Mbps | 72 | 106–114 |
| 24 Mbps | 96 | 142–153 |
| 36 Mbps | 144 | 214–231 |
| 48 Mbps | 192 | 286–309 |
| 54 Mbps | 216 | 322–348 |

This illustrates an important point:

**frame duration alone does not identify the transmission rate.**

Timing can reduce the possible combinations, but the **decoded SIGNAL field provides the actual RATE and LENGTH information** required by the receiver.

---

## 5. Real Over-the-Air Reception with ADALM-Pluto

The most important experiment of Week 8 was the transition from recorded samples to a **real RF source**.

The File Source used during the previous experiments was replaced by an **ADALM-Pluto SDR Source**.

The receiver was configured as follows:

| Parameter | Value |
|---|---:|
| Center frequency | **5.18 GHz** |
| Sample rate | **20 MS/s** |
| RF bandwidth | **20 MHz** |
| Sync Short threshold | **0.56** |
| Correlation window | **48 samples** |
| Sync Long length | **320 samples** |

The complete processing chain became:

`ADALM-Pluto → Frame Detection → WiFi Sync Short → WiFi Sync Long → Stream to Vector → FFT → WiFi Frame Equalizer → WiFi Decode MAC → WiFi Parse MAC → Wireshark Connector`

This configuration allowed the same receiver studied during the previous weeks to operate directly on samples acquired from the RF environment.

---

### 5.1 Final OTA Receiver Flowgraph

<p align="center">
  <img width="100%" alt="Final GNU Radio OTA receiver" src="https://github.com/user-attachments/assets/dae93bff-9c9c-4351-99e2-7d625f675a06" />
  <br>
  <strong>Figure 6 – Final GNU Radio receiver used for over-the-air reception with the ADALM-Pluto.</strong>
</p>

The synchronization and decoding blocks themselves were not replaced.

The main difference is the source of the samples: instead of reading a previously recorded binary file, the samples now come directly from the PlutoSDR.

This provides an end-to-end test of the complete receiver.

If one of the synchronization or decoding stages fails, no valid MAC frame will appear at the output. Successfully recovering a valid Beacon and its SSID therefore represents a much stronger validation than observing only the detector metric.

---

### 5.2 Successful Decoding of a Real Access Point

The receiver was run at **5.18 GHz**.

Real IEEE 802.11 frames were successfully decoded from the received RF signal.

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

This result demonstrates successful operation of the **entire receiver**, not only frame detection.

For the SSID to appear correctly, the receiver must have successfully performed:

**RF reception → frame detection → synchronization → FFT → channel equalization → PHY decoding → MAC parsing**

The recovered SSID therefore provides direct evidence that meaningful information transmitted by a real access point reached the MAC layer correctly.

It also directly answers the Week 8 question of whether the receiver can see frames transmitted by a real access point.

---

### 5.3 Inspection of the Decoded Frames in Wireshark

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

Therefore, the Wireshark capture provides additional confirmation that the complete PHY and MAC decoding chain is working.

---

## 6. Influence of the ADALM-Pluto RX Gain

Once OTA reception was working, we investigated how one physical receiver parameter affects decoding performance: the **ADALM-Pluto RX gain**.

Unlike multiplying a prerecorded signal digitally, changing this parameter modifies the actual RF gain applied by the receiver hardware before the samples are processed by GNU Radio.

---

### 6.1 Experimental Protocol

The following parameters were kept constant:

- center frequency: **5.18 GHz**;
- sample rate: **20 MS/s**;
- threshold: **0.56**;
- correlation window: **48 samples**;
- same Pluto position;
- same access point;
- same receiver flowgraph.

Only the RX gain was modified.

The tested values were:

$$
0,\;10,\;20,\;30,\;40,\;50,\;60\text{ dB}
$$

Each configuration was measured for exactly **30 seconds**.

Using the same measurement duration was important because Wi-Fi traffic changes continuously. Counts obtained from acquisitions of different durations would not provide a fair comparison.

---

### 6.2 Choice of the Performance Metric

Two values were extracted from each PCAP capture:

- total number of decoded frames;
- number of Beacon frames transmitted by `Vodafone-AC73F7`.

The second value was selected as the main comparison metric.

The total number of decoded frames depends strongly on the instantaneous activity of every nearby Wi-Fi device. A busy 30-second period can therefore contain many more frames even if the receiver configuration itself is not better.

In contrast, following the **same frame type from the same access point** gives a more consistent indication of decoding performance.

For this reason, the Vodafone Beacon count is used as the main result of this experiment.

---

### 6.3 RX Gain Results

| RX Gain (dB) | All decoded frames | Vodafone Beacons / 30 s |
|---:|---:|---:|
| 0 | 162 | 0 |
| 10 | 21 | 2 |
| 20 | 2572 | 41 |
| 30 | 1010 | 47 |
| 40 | 984 | **48** |
| 50 | 107 | 41 |
| 60 | 51 | 37 |

<p align="center">
  <img width="85%" alt="Influence of Pluto RX gain" src="https://github.com/user-attachments/assets/9805ec90-1b57-4a54-b4f2-d6c331ecf837" />
  <br>
  <strong>Figure 9 – Number of successfully decoded Vodafone-AC73F7 Beacon frames as a function of the ADALM-Pluto RX gain. Each measurement lasted 30 seconds.</strong>
</p>

The effect of the RF gain is clearly visible.

At **0 dB**, no Beacon from the selected access point was successfully decoded.

At 10 dB, only two were decoded.

Increasing the gain to 20 dB produced a large improvement, with 41 decoded Beacons.

The results remained high around 30–40 dB:

- 30 dB → 47 Beacons;
- 40 dB → **48 Beacons**.

The highest measured value was therefore obtained at **40 dB**.

However, increasing the gain further did not improve the result:

- 50 dB → 41 Beacons;
- 60 dB → 37 Beacons.

The experiment therefore shows that increasing RF gain does **not necessarily produce a continuous improvement** in successful decoding.

Under our experimental conditions, the best region was approximately **30–40 dB**.

This does not mean that 40 dB is a universal optimum. The appropriate gain depends on the received signal strength, the position of the receiver, interference and the RF environment.

---

## 7. Additional OTA Validation of the Correlation Window

### 7.1 Why Revisit the Window Size?

The influence of the correlation window `window_size` was already introduced and studied during **Week 1**, when we analysed the frame-detection metric.

The window determines how many samples are used when evaluating the repeated short-preamble structure.

However, the previous work mainly focused on understanding the detector itself.

Now that the complete receiver works over the air, we decided to revisit this parameter using the **real ADALM-Pluto receiver**.

This is therefore not a replacement for the Week 1 analysis.

Instead, it provides an additional practical validation of the same parameter at the level of the **complete end-to-end receiver**.

Our reference value throughout the project was:

$$
N_{Win}=48
$$

samples.

---

### 7.2 Role of the Correlation Window

The short training sequence contains a periodic structure with a period of 16 samples at 20 MS/s.

The detector compares the received signal with a delayed version of itself and averages the correlation over a finite window.

The value of `window_size` therefore controls the amount of information used to estimate this correlation.

If the window is too short, the detector uses fewer samples and the metric may become less robust.

A larger window averages over more samples and can provide a more stable estimate.

However, increasing the window indefinitely does not necessarily improve the complete receiver. The detector must still correctly identify the beginning of the frame and provide suitable timing information to the following synchronization stages.

The objective of the OTA experiment was therefore to observe how different window sizes affect the **final number of successfully decoded MAC frames**, rather than only the detector metric.

---

### 7.3 Experimental Protocol

To isolate the influence of the window size, all other important parameters were kept constant:

- center frequency: **5.18 GHz**;
- Pluto RX gain: **40 dB**;
- sample rate: **20 MS/s**;
- detection threshold: **0.56**;
- minimum plateau: **2**;
- same access point;
- same Pluto position;
- measurement duration: **30 seconds per configuration**.

The tested window sizes were:

$$
16,\;32,\;48,\;64,\;80
$$

samples.

As for the gain experiment, the number of decoded `Vodafone-AC73F7` Beacon frames was used as the main comparison metric.

---

### 7.4 Window Size Results

| Window size | All decoded frames | Vodafone Beacons / 30 s |
|---:|---:|---:|
| 16 | 0 | 0 |
| 32 | 1018 | 44 |
| 48 | 970 | **52** |
| 64 | 1220 | 36 |
| 80 | 1396 | 48 |

The result for **16 samples** is particularly clear: no frames were successfully decoded during the 30-second acquisition.

This indicates that, in our OTA configuration, such a short correlation window did not provide sufficiently robust frame detection for the rest of the receiver chain.

Increasing the window to 32 samples strongly improved the result, with 44 decoded Vodafone Beacons.

The highest number of Beacons from the selected access point was obtained with:

$$
\boxed{N_{Win}=48}
$$

with **52 successfully decoded Beacons in 30 seconds**.

This is particularly interesting because 48 samples is also the reference value that had been used throughout most of the project.

At 64 samples, the number decreased to 36 Beacons, while 80 samples produced 48 Beacons.

Therefore, the experiment does not show that increasing the window continuously improves performance.

Instead, it confirms that the correlation window represents a trade-off and that **48 samples provided the best result among the tested values under our experimental conditions**.

The total number of decoded frames should again be interpreted carefully.

For example, 80 samples produced more total decoded frames than 48 samples, but fewer Beacons from the selected access point.

This is why the controlled Beacon metric is more useful for comparing the different configurations.

---

### 7.5 Relation with the Week 1 Analysis

The Week 1 experiment helped us understand the role of `window_size` in the mathematical frame-detection metric.

The Week 8 OTA experiment provides a complementary result.

It shows that changing the window does not only change the detector output: it can also affect the final number of frames that successfully pass through **all subsequent receiver stages**.

The two experiments therefore address the same parameter at two different levels:

| Week 1 | Week 8 |
|---|---|
| Study of the frame-detection metric | End-to-end OTA receiver validation |
| Recorded signal | Real RF signal with PlutoSDR |
| Effect on autocorrelation behaviour | Effect on successfully decoded MAC frames |
| Understanding the detector | Validating the complete receiver |

This additional experiment therefore confirms the practical importance of the window-size parameter while remaining consistent with the work already performed during Week 1.

---

## 8. Interoperability

### 8.1 Interoperability in the Reference Paper

The reference paper evaluates the receiver with real IEEE 802.11a/g/p transmitters in order to verify interoperability.

This is an important validation step because a receiver that works only with artificially generated or prerecorded samples is not necessarily able to decode transmissions produced by real hardware.

For IEEE 802.11g operating in pure OFDM mode, the authors report receiving several kinds of frames, including:

- management frames such as Beacons;
- data frames;
- control frames such as RTS.

The receiver was also tested with **IEEE 802.11a at 5 GHz and 20 MHz bandwidth**, where captured radio packets could also be decoded.

The paper additionally discusses IEEE 802.11p operation with a reduced 10 MHz bandwidth.

The main objective of these experiments is therefore to demonstrate that the GNU Radio implementation can process frames transmitted by real IEEE 802.11 devices.

---

### 8.2 Comparison with Our Receiver

Our Week 8 experiment follows the same general principle.

The reference implementation used an Ettus USRP platform, while our experiment used an **ADALM-Pluto SDR**.

Our receiver was configured with:

- center frequency: **5.18 GHz**;
- RF bandwidth: **20 MHz**;
- sample rate: **20 MS/s**.

The complete GNU Radio processing chain successfully decoded real transmissions.

The frames observed included:

- Beacon;
- ACK;
- RTS;
- Block ACK.

In addition, the SSID `Vodafone-AC73F7` was successfully recovered from a real Beacon frame.

This result provides experimental evidence that our complete receiver can operate with real Wi-Fi transmissions and not only with the prerecorded samples used during the previous weeks.

The result is therefore consistent with the main objective of the interoperability experiments described in the reference paper.

---

## 9. Offline Analysis vs. Real OTA Decoding

The two approaches used during Week 8 are complementary.

| Offline recorded-signal analysis | Real OTA experiment |
|---|---|
| Allows detailed waveform inspection | Tests the complete receiver |
| Studies autocorrelation and timing | Uses a real RF front-end |
| Identifies candidate OFDM bursts | Produces actual decoded MAC frames |
| Measures burst duration | Extracts frame type and SSID |
| Useful for understanding the PHY | Validates end-to-end operation |
| Can be repeated on identical samples | Tests realistic RF conditions |
| Does not by itself prove MAC decoding | Demonstrates successful MAC decoding |

The offline analysis helps us understand **why a particular region of the signal may correspond to an OFDM frame**.

The OTA experiment answers a different and more practical question:

**Can the complete receiver actually decode a real transmission?**

In our case, the answer is yes.

The successful extraction of valid MAC frames and an access-point SSID provides much stronger validation than observing only an autocorrelation peak or an RF burst.

---

## 10. Main Week 8 Results

The main results obtained during Week 8 can be summarized as follows:

| Experiment | Main result |
|---|---|
| Offline capture analysis | 162 strict OFDM candidates identified |
| Real OTA reception | Successful reception at 5.18 GHz |
| MAC decoding | Beacon, ACK, RTS and Block ACK frames observed |
| Access-point identification | `Vodafone-AC73F7` successfully extracted |
| Wireshark inspection | Decoded frames successfully exported to PCAP |
| RX gain variation | Best measured region around 30–40 dB |
| RX gain maximum | 48 Vodafone Beacons / 30 s at 40 dB |
| Window variation | Best tested value: 48 samples |
| Window result | 52 Vodafone Beacons / 30 s at `window_size = 48` |

These results show that the complete receiver works beyond the individual blocks studied during the previous weeks.

---

## 11. Conclusions

Week 8 completed the transition from studying individual receiver operations to validating the **complete IEEE 802.11 OFDM receiver**.

The first part of the work used recorded baseband signals to study candidate OFDM frames in detail.

This analysis allowed us to investigate frame timing, preamble detection and the relationship between burst duration and the SIGNAL field.

It also demonstrated an important limitation of the frame detector: a high autocorrelation value alone is not sufficient to prove that a complete valid IEEE 802.11 frame has been received.

This was clearly visible when comparing the approximately 4,930 initial autocorrelation candidates with the 162 candidates that also satisfied the stricter detection criteria.

The main validation was then performed over the air using an **ADALM-Pluto SDR**.

At **5.18 GHz and 20 MS/s**, the complete GNU Radio receiver successfully decoded real IEEE 802.11 frames.

A Beacon frame from the `Vodafone-AC73F7` access point was decoded up to the MAC layer, including its frame subtype and SSID.

The decoded frames were also exported in PCAP format and inspected in Wireshark. Several different MAC frame types were observed, including Beacon, ACK, RTS and Block ACK frames.

This confirms successful operation of the complete chain:

**RF reception → frame detection → synchronization → FFT → channel equalization → decoding → MAC parsing → packet inspection**

Two receiver parameters were also evaluated in the real OTA configuration.

The ADALM-Pluto RX gain experiment showed that very low gain values prevented reliable reception, while the best measured performance was obtained around **30–40 dB**. The highest value in our controlled experiment was **48 Vodafone Beacons in 30 seconds at 40 dB**.

The additional correlation-window experiment confirmed the importance of the `window_size` parameter previously studied during Week 1.

A window of 16 samples produced no successfully decoded frames, while **48 samples produced the highest number of decoded Vodafone Beacons in our experiment: 52 in 30 seconds**.

These experiments also show that receiver parameters cannot simply be increased to improve performance.

Both the RF gain and the correlation window exhibit a useful operating region rather than a continuously increasing performance.

Finally, the OTA results reproduce the main objective of the interoperability experiments described in the reference paper: demonstrating that an SDR-based OFDM receiver can successfully decode frames transmitted by **real IEEE 802.11 devices**.

Week 8 therefore validates both our understanding of the receiver architecture and the practical operation of the complete implementation.

---

## 12. References

1. B. Bloessl, M. Segata, C. Sommer and F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, SRIF 2013.
2. IEEE 802.11 standard – OFDM physical layer.
3. Ana Aguiar, *Digital Communications – SDR Project – Guide to Work through the 802.11a Receiver Article*.