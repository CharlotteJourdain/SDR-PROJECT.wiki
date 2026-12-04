# Week 8 – IEEE 802.11a/g OFDM Receiver in GNU Radio: Decoding, Interoperability and Capture Analysis

## 1. Week 8 Objectives

1. **Understand the decoding process (Section 2.8 of the paper).**
2. **Try the 802.11a receiver with a real access point and check whether frames are received.** Since no ADALM-Pluto is available, recorded `.bin` captures from a real environment are used instead; the live test is left pending hardware.
3. **Read the Interoperability section (Section 3 of the paper, "Section 8" in the course guide)** and relate it to the receiver and the captures.

## 2. Environment and Material

- GNU Radio Companion with the gr-ieee802-11 module (GNU Radio version: ___).
- Operating system: Windows. Python 3.14 for the analysis scripts (numpy, matplotlib).
- 3 `.bin` captures, 20 MS/s, channel 6 (2.437 GHz). Captures analysed so far: **1 of 3** (10.00 s, 1.6 GB, fc32 format, complex float32).
- Hardware: **ADALM-Pluto not available** at this stage.

<img width="100%" alt="Captura de pantalla (92)" src="https://github.com/user-attachments/assets/2269c6b0-90de-4b6b-bc1f-e04eec108fa7" />


## 3. What We Have Seen: Decoding Theory (Section 2.8)

Decoding has two parts, linked by the SIGNAL field.

### 3.1 Decoding chain and GNU Radio blocks

| Stage | Block | What it does |
|---|---|---|
| Frame detection | Autocorrelation (delay 16, window 48) + WiFi Sync Short | Detects the short preamble (STS) through a correlation plateau close to 1 |
| Fine synchronisation | WiFi Sync Long | Uses the long preamble (LTF) for fine timing and frequency offset |
| Demodulation | Stream to Vector (64) + FFT (rectangular window) | Converts each OFDM symbol to the frequency domain |
| Equalisation and demapping | WiFi Frame Equalizer | Channel estimation with the LTF (LS), phase correction with 4 pilots, extraction of 48 data subcarriers and demapping. Decodes the SIGNAL (BPSK 1/2) |
| Payload decoding | WiFi Decode MAC | Deinterleaving, depuncturing, Viterbi, descrambling and FCS check (CRC-32) |
| Interpretation | WiFi Parse MAC + Message Debug | Type/subtype, addresses, beacon SSID |

### 3.2 The SIGNAL field

It is a 24-bit OFDM symbol, always BPSK with rate 1/2 coding: RATE (bits 0–3), reserved (4), LENGTH (5–16, in bytes), parity (17) and zero tail (18–23). It tells the rest of the chain how many symbols the frame has and which modulation and code rate to use for demapping.

### 3.3 Payload (DATA)

1. Demapping according to the constellation (BPSK, QPSK, 16-QAM, 64-QAM).
2. Deinterleaving (two permutations depending on N_CBPS and N_BPSC).
3. Depuncturing (insertion of erasures for the 2/3 and 3/4 code rates).
4. Viterbi (K = 7, polynomials 133 and 171 octal; in libfec they appear as 0x6d and 0x4f because of the inverted-bit convention, but it is the same code).
5. Descrambling (the initial state is deduced from the first 7 bits of SERVICE, which are zero).
6. FCS check (CRC-32).

### 3.4 Relationship between duration and SIGNAL

An 802.11a/g frame lasts **T = 16 µs (preamble) + 4 µs (SIGNAL) + 4 µs · N_SYM**, with

**N_SYM = ⌈(16 + 8L + 6) / N_DBPS⌉**

where L is the length in bytes (MAC header + FCS) and N_DBPS is the number of data bits per symbol. Measuring T gives N_SYM = (T − 20)/4, and for each rate L satisfies (N_SYM − 1)·N_DBPS < 22 + 8L ≤ N_SYM·N_DBPS.

| Rate | Modulation and coding | N_DBPS |
|---|---|---|
| 6 Mbps | BPSK 1/2 | 24 |
| 9 Mbps | BPSK 3/4 | 36 |
| 12 Mbps | QPSK 1/2 | 48 |
| 18 Mbps | QPSK 3/4 | 72 |
| 24 Mbps | 16-QAM 1/2 | 96 |
| 36 Mbps | 16-QAM 3/4 | 144 |
| 48 Mbps | 64-QAM 2/3 | 192 |
| 54 Mbps | 64-QAM 3/4 | 216 |

Check with the standard's example (100 bytes at 36 Mbps): ⌈822/144⌉ = 6 symbols, i.e. 44 µs.

Reference durations computed with the formula:

| Frame | L (bytes) | At 6 Mbps | At 24 Mbps |
|---|---|---|---|
| ACK / CTS | 14 | 6 symbols, 44 µs | 2 symbols, 28 µs |
| RTS | 20 | 8 symbols, 52 µs | 2 symbols, 28 µs |
| Beacon (~200 B) | 200 | 68 symbols, 292 µs | 17 symbols, 88 µs |

## 4. Flowgraph and GNU Radio Problems

### 4.1 Flowgraph used

File Source → Throttle → autocorrelation (delay 16, window 48, normalisation) → WiFi Sync Short → Delay → WiFi Sync Long → Stream to Vector (64) → FFT → WiFi Frame Equalizer → WiFi Decode MAC → WiFi Parse MAC → Message Debug.

## 5. What We Have Analysed

### 5.1 Purpose of this analysis

Section 2.8: the on-air duration of a frame is linked to the SIGNAL through the formula in 3.4. If the duration is measured and the SIGNAL is then decoded, both can be checked against each other, which shows that the chain is understood and not just read about.

### 5.2 Method (Python scripts on the `.bin`)

1. Reading the file (fc32, 20 MS/s) and checking the format.
2. Short preamble detection with autocorrelation (delay 16, window 48; same idea as Sync Short), requiring a plateau of at least 64 samples.
3. Confirmation with the long preamble (64-sample periodicity).
4. Requirement of a **rising edge**: before the preamble the power must be at the noise floor, to discard detections inside another burst.
5. Measurement of burst duration and computation of N_SYM.

### 5.3 Results on capture 1

| Metric | Value |
|---|---|
| Size and duration | 1,600,000,000 bytes, 10.00 s (fc32 confirmed) |
| Maximum amplitude | 0.0938 |
| Mean power | 2.854e-4 |
| Noise floor (median power) | ~1.25e-5 to 1.65e-5 depending on the script |
| 4 µs blocks above threshold | 21.72 % (the channel is very busy) |
| Candidates with an autocorrelation plateau | ~4,930 |
| Of which start from silence (rising edge) | 725 |
| And also confirmed by the long preamble | **162** (lower bound) |

The fc32 format is correct, the capture contains traffic, and there are frames that look like OFDM. These figures are **candidates under a strict criterion**, not an exact frame count.

### 5.4 Observations on the plots

- **Clean frame (t = 676.868 ms):** flat noise around −60 dB, a clear rising edge, a stable plateau and a clean fall. It looks like a real frame and is the best candidate to decode with GNU Radio (sample 13,537,360).
<img width="100%"  alt="trama_2" src="https://github.com/user-attachments/assets/21d46cf7-dafb-4530-95cd-2c6e02204a45" />

- **Two frames separated by a SIFS (t = 677.006 ms and 677.080 ms):** after a frame of about 58 µs there is a gap in the noise of about 16 µs, which is a SIFS, and then another burst starts. This is the typical data + ACK pattern. It is a reading based on the timing pattern; it can only be confirmed by decoding the content.
<img width="100%" alt="trama_3" src="https://github.com/user-attachments/assets/4ca352fc-2989-4910-8e39-bbfa6dbc7d95" />
<img width="100%" alt="trama_1" src="https://github.com/user-attachments/assets/e2fe3c28-ad55-4710-b005-10e0de278e40" />


- **~811 µs burst (t = 28.685 ms), discarded:** the power was already high 20 µs before the detected instant (no rising edge) and the envelope was almost constant, with no preamble/SIGNAL/data structure. It is more compatible with another technology (for example 802.11b DSSS/CCK) or a continuous emission. This motivated adding the rising-edge check, and it shows that the detector alone is not enough to claim that a burst is OFDM a/g.
<img width="1300" height="520" alt="primera_trama" src="https://github.com/user-attachments/assets/fd375b61-9a04-4f8e-ba3d-a4227a0ab55d" />


## 6. Worked Example for 2.8 (illustrative, N_SYM = 13)

Suppose a 72 µs burst: N_SYM = (72 − 20)/4 = 13. Compatible lengths per rate:

| Rate | N_DBPS | Compatible L (bytes) |
|---|---|---|
| 6 Mbps | 24 | 34 – 36 |
| 9 Mbps | 36 | 52 – 55 |
| 12 Mbps | 48 | 70 – 75 |
| 18 Mbps | 72 | 106 – 114 |
| 24 Mbps | 96 | 142 – 153 |
| 36 Mbps | 144 | 214 – 231 |
| 48 Mbps | 192 | 286 – 309 |
| 54 Mbps | 216 | 322 – 348 |

Conclusions from the example:

- **Duration alone does not identify the rate**: every rate is compatible with some length.
- It can be narrowed down using the expected frame type (ACK/CTS = 14 bytes, RTS = 20 bytes), the timing context (an ACK arrives one 16 µs SIFS after the data frame) and, above all, the **decoded SIGNAL**, which gives the exact RATE and LENGTH.
- Duration can also rule out rates: a long burst combined with the 2,346-byte limit of a MAC frame makes the high rates impossible.

## 7. Interoperability 

### 7.1 Summary of the paper

- **Goal:** verify basic compliance with 802.11a/g/p, not measure performance (no PDR).
- **Setup:** USRP N210 with XCVR2450 as the RF front-end.
- **802.11g:** the ERP-OFDM mode (pure OFDM) was used in an ad hoc network, because the receiver only supports OFDM. Beacons, data and control frames such as RTS were overheard.
- **802.11a:** the same, but at 5 GHz; everything was decoded.
- **MCS:** BPSK and QPSK with code rates 1/2 and 3/4 (four schemes), all verified.
- **Performance:** no overruns at 20 Msps; they conclude that the algorithm works, is fast enough and is correctly implemented.
- **Limitation:** the detection block passes a fixed number of samples to the rest of the flowgraph, so many CTS frames are missed (the receiver is still synchronised to the preceding RTS).
- **802.11p:** 10 MHz, rates halved (3 to 27 Mbit/s), tested with Cohda MK2 and Unex; everything was decoded.

## 8. Conclusions

1. The 802.11a/g decoding chain is explained end to end, including SIGNAL and payload, and related to the GNU Radio blocks.
2. Frame duration and SIGNAL are linked through N_SYM; duration alone does not identify the rate, but it bounds the possible lengths. Only the decoded SIGNAL fixes RATE and LENGTH.
3. Capture 1 contains real traffic that looks like OFDM a/g (162 strong frames confirmed in 10 s, as a lower bound) and also emissions that are not. This is consistent with channel 6 in the 2.4 GHz band, where 802.11b and HT coexist and this receiver cannot decode them.
4. A power and autocorrelation detector is not enough on its own: requiring a rising edge and confirming with the long preamble was necessary to avoid false positives.
5. Full decoding with GNU Radio is still pending; it is not claimed that the receiver decodes these captures until real RATE, LENGTH and FCS values are obtained.
6. Process lesson: the scripts themselves also had errors (duplicates, a 4 µs bias) that were found by checking them against the plots.

## 9. References

- Bloessl, Segata, Sommer, Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio".
- IEEE 802.11-2016 (OFDM physical layer).