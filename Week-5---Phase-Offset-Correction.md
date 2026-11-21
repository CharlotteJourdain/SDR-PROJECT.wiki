# Week 5 – Phase Offset Correction

## 1. Objectives

The objective of Week 5 is to understand the **phase offset correction** performed in the IEEE 802.11 OFDM receiver after the FFT.

According to the project guide, the main questions addressed during this week are:

- Why is phase correction necessary?
- Where is the phase offset estimated in the implementation?
- How is the phase correction applied?
- Which values are modified by the correction?

The same receiver configuration used during the previous weeks was kept for the experimental part. In particular, the same Channel 36 recording and synchronization parameters were used.

---

## 2. Why is Phase Correction Necessary?

After frame detection and symbol alignment, the received OFDM symbols are converted from the time domain to the frequency domain using a **64-point FFT**.

However, synchronization is not perfect. The transmitter and receiver sampling clocks are not perfectly synchronized, and small residual synchronization errors can remain after the previous synchronization stages.

These residual errors affect the phase of the frequency-domain OFDM symbols. If they are not corrected, the constellation points move away from their expected positions, making symbol decisions less reliable.

A common phase rotation can be represented as:

`Y_rot[k] = Y[k] * exp(j beta)`

The receiver estimates this rotation and compensates it using the opposite rotation:

`Y_corr[k] = Y[k] * exp(-j beta)`

In the GNU Radio receiver, this processing is performed in the **WiFi Frame Equalizer**, after the FFT.

The relevant part of the receiver chain is:

**WiFi Sync Long → Stream to Vector (64) → FFT (64) → WiFi Frame Equalizer → WiFi Decode MAC**

---

## 3. Pilot Subcarriers

IEEE 802.11 OFDM uses four dedicated **pilot subcarriers** located at:

`k = -21, -7, +7, +21`

These positions are defined by IEEE 802.11 and are therefore **not parameters chosen experimentally**.

The pilots carry known BPSK values. Their polarity follows a predefined sequence that is also known by the receiver.

Since the receiver knows the expected pilot values, the received pilots provide a **phase reference**. By comparing the received pilots with their expected values, the receiver can estimate the residual phase rotation affecting the current OFDM symbol.

The article explains that the phase offset is related to imperfect synchronization and that the four pilot subcarriers are used to estimate and compensate this residual phase error.

---

## 4. Phase Offset Estimation in the Code

The phase correction is implemented in the **WiFi Frame Equalizer**.

The corresponding source file is:

`lib/frame_equalizer_impl.cc`

The block receives vectors containing the **64 complex frequency-domain values produced by the FFT**.

### 4.1 Sampling Offset Compensation

Before estimating the common phase rotation, the implementation first compensates the residual sampling offset:

```cpp
for (int i = 0; i < 64; i++) {
    current_symbol[i] *= exp(gr_complex(
        0,
        2 * M_PI * d_current_symbol * 80 *
        (d_epsilon0 + d_er) * (i - 32) / 64
    ));
}
```

This correction depends on the subcarrier index `i`. It compensates a residual phase slope across the OFDM subcarriers.

This is different from the common phase correction described below.

### 4.2 Pilot Polarity

For each DATA symbol, the implementation determines the expected pilot polarity:

```cpp
gr_complex p =
    equalizer::base::POLARITY[(d_current_symbol - 2) % 127];
```

The pilot polarity changes according to a predefined sequence. Because the receiver knows this sequence, it knows the expected signs of the pilots for the current OFDM symbol.

### 4.3 Estimation of `beta`

The four received pilots are then combined to estimate the common phase rotation:

```cpp
beta = arg(
    (current_symbol[11] * p)
  + (current_symbol[39] * p)
  + (current_symbol[25] * p)
  + (current_symbol[53] * -p)
);
```

With the shifted FFT indexing used by the receiver, these positions correspond to the four IEEE 802.11 pilot subcarriers:

`k = -21, -7, +7, +21`

The expected pilot signs are taken into account before the values are added.

The phase of the resulting complex sum gives the estimate `beta`.

In simplified form:

`beta = phase(sum of the four corrected pilot values)`

Therefore, `beta` represents the common residual phase rotation estimated from the pilots for the current OFDM symbol.

---

## 5. How is the Phase Corrected?

Once `beta` has been estimated, the opposite rotation is applied to the complete OFDM symbol:

```cpp
for (int i = 0; i < 64; i++) {
    current_symbol[i] *= exp(gr_complex(0, -beta));
}
```

In simplified form:

`Y_corr[k] = Y[k] * exp(-j beta)`

for `k = 0, ..., 63`.

Therefore, **all 64 complex frequency-domain values of the current OFDM symbol are modified**.

The factor `exp(-j beta)` has magnitude 1. The operation therefore rotates the complex values in the I/Q plane without intentionally changing their magnitude.

After this phase correction, the corrected symbol is passed to the selected channel equalizer:

```cpp
d_equalizer->equalize(
    current_symbol,
    d_current_symbol,
    symbols,
    out + o * 48,
    d_frame_mod
);
```

The relevant processing order in the actual implementation is therefore:

**FFT output → sampling-offset compensation → pilot-based estimation of `beta` → common phase correction → channel equalization**

This order is important: the pilots are used to estimate `beta` **before** the call to the channel equalizer.

---

## 6. Tracking Residual Errors

The Frame Equalizer also uses the pilots to track residual synchronization errors during the reception of a frame.

A residual error is estimated by comparing the current pilot values with those from the previous OFDM symbol.

For DATA symbols, this estimate is progressively updated using:

```cpp
double alpha = 0.1;
d_er = (1 - alpha) * d_er + alpha * er;
```

The pilot subcarriers therefore have two related roles:

1. estimating the common phase rotation of the current OFDM symbol;
2. helping track residual sampling and synchronization errors during the frame.

---

## 7. Experimental Verification

A simple experiment was performed to observe the phase correction while keeping the receiver configuration used during the previous weeks.

The parameters were:

| Parameter | Value |
|---|---|
| Input recording | `Sample1_20MHz_Channel36.bin` |
| Sample rate | 20 MHz |
| Channel | 36 |
| Sync Short threshold | 0.56 |
| Sync Long length | 320 samples |
| Delay | 320 samples |
| FFT size | 64 |
| Pilot subcarriers | -21, -7, +7, +21 |

No synchronization parameter was modified for this experiment. The objective was to observe the phase correction under the normal receiver configuration.

### 7.1 Constellation at the Output of the WiFi Frame Equalizer

The `symbols` output of the **WiFi Frame Equalizer** was connected to a `PDU to Tagged Stream` block followed by a `QT GUI Constellation Sink`.

The experimental branch was therefore:

**WiFi Frame Equalizer (`symbols`) → PDU to Tagged Stream → QT GUI Constellation Sink**

<p align="center">
  <img width="484" height="392" alt="Screenshot 2026-11-21 at 20 47 18" src="https://github.com/user-attachments/assets/54202603-4d21-4559-b3d8-ff0324f4f14d" />
  <br>
  <strong>Figure 1 – BPSK constellation observed at the <code>symbols</code> output of the WiFi Frame Equalizer.</strong>
</p>
Two main clusters can be observed around the expected BPSK constellation positions:

`-1 + j0` and `+1 + j0`

The received points are not perfectly concentrated because the real recording contains noise and residual distortions. Nevertheless, the two BPSK states are clearly distinguishable.

This result shows the constellation produced by the complete Frame Equalizer processing in the actual GNU Radio receiver.

---

### 7.2 Before and After Pilot-Based Phase Correction

To observe the effect of the pilot-based phase correction more specifically, the FFT output was also recorded using a `File Sink`.

The File Sink was connected directly to the FFT output, in parallel with the WiFi Frame Equalizer:

**FFT → WiFi Frame Equalizer**

**FFT → File Sink → `week05_fft.bin`**

Therefore, `week05_fft.bin` contains frequency-domain vectors **before the WiFi Frame Equalizer performs its phase correction and channel equalization**.

The same received DATA symbols were then analysed offline in two conditions.

#### Before pilot-based phase correction

The two Long Training Symbols (LTS) were used to estimate and compensate the channel, but no additional pilot-based phase rotation was applied.

#### After pilot-based phase correction

The four pilots:

`k = -21, -7, +7, +21`

were used to estimate the residual common phase rotation of each DATA symbol.

The opposite rotation was then applied to the DATA symbols.

<p align="center">
  <img width="1157" height="591" alt="Screenshot 2026-11-21 at 20 47 48" src="https://github.com/user-attachments/assets/37bbc435-fbe6-4546-ac72-07ccc5420002" />
  <br>
  <strong>Figure 2 – DATA constellation before and after pilot-based phase correction.</strong>
</p>
The experiment used:

- **190 accepted frames**;
- **8 DATA OFDM symbols per frame**.

Before the pilot-based correction, the two BPSK clusters show a larger dispersion in the quadrature direction.

After correction, the clusters are more concentrated around `Q = 0`, which corresponds to the expected axis of an ideal BPSK constellation.

This result is consistent with the expected effect of phase correction: part of the residual common phase rotation affecting the DATA symbols is removed.

---

## 8. Error Vector Magnitude

The difference between the two constellations was quantified using the **Error Vector Magnitude (EVM)**.

EVM measures the distance between a received constellation point and its corresponding ideal constellation point.

For BPSK, the ideal constellation points are:

`-1 + j0` and `+1 + j0`

The normalized RMS EVM used in this experiment was:

`EVM = sqrt( sum(|x_received - x_ideal|^2) / sum(|x_ideal|^2) )`

A smaller EVM means that the received constellation is closer to the ideal constellation.

The measured values were:

| Configuration | EVM |
|---|---:|
| Before pilot-based phase correction | **0.136** |
| After pilot-based phase correction | **0.115** |

The relative reduction is:

`(0.136 - 0.115) / 0.136 * 100 = 15.4%`

The pilot-based phase correction therefore reduced the measured EVM by approximately **15%**.

This numerical result agrees with the constellation plots: after correction, the received points are more concentrated around the expected BPSK axis.

EVM is used here only as an **experimental metric** to quantify the difference between the two constellations. It is not part of the phase-correction algorithm itself.

---

## 9. Answers to the Week 5 Guide Questions

### Why do we need to correct the phase?

The transmitter and receiver are not perfectly synchronized, and residual synchronization errors can remain after the previous synchronization stages.

These errors affect the phase of the frequency-domain OFDM symbols. Without correction, the constellation points move away from their expected positions, making symbol decisions less reliable.

### Where is the phase offset estimated?

The phase offset is estimated in the **WiFi Frame Equalizer**, implemented in:

`lib/frame_equalizer_impl.cc`

For DATA symbols, the four pilot subcarriers are used to calculate the common phase estimate `beta`.

### How is the phase corrected?

The common phase rotation is corrected by multiplying the complete OFDM symbol by:

`exp(-j beta)`

In the implementation:

```cpp
for (int i = 0; i < 64; i++) {
    current_symbol[i] *= exp(gr_complex(0, -beta));
}
```

### Which values are changed?

All **64 complex FFT values of the current OFDM symbol** are multiplied by the common phase-correction factor.

Immediately before this operation, the Frame Equalizer also applies a subcarrier-dependent correction to compensate the residual sampling offset.

---

## 10. Conclusion

During Week 5, the **phase offset correction** stage of the IEEE 802.11 OFDM receiver was studied.

The main conclusions are:

- residual synchronization errors can affect the phase of the received OFDM symbols;
- IEEE 802.11 uses four pilot subcarriers located at `k = -21, -7, +7, +21`;
- their expected values are known by the receiver and provide a phase reference;
- the WiFi Frame Equalizer first compensates the residual sampling offset;
- it then estimates the common phase rotation `beta` using the four pilots;
- all 64 frequency-domain values are rotated by `exp(-j beta)` before channel equalization;
- the GNU Radio output shows the expected BPSK constellation around -1 and +1;
- experimentally, the pilot-based correction reduced the measured EVM from **0.136 to 0.115**, corresponding to a reduction of approximately **15%**.

The experiment therefore confirms the practical role of the pilot subcarriers in correcting residual phase errors before the received DATA symbols are decoded.

---

## 11. References

[1] B. Bloessl, M. Segata, C. Sommer and F. Dressler, **“An IEEE 802.11a/g/p OFDM Receiver for GNU Radio,”** SRIF 2013, Section 2.5.

[2] A. Aguiar, **“Guide to Work through the 802.11a Receiver Article,”** Digital Communications – SDR Project, Week 5.

[3] B. Bloessl, **gr-ieee802-11**, GNU Radio IEEE 802.11 receiver implementation, `lib/frame_equalizer_impl.cc`.