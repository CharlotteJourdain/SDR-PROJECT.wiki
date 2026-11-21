# Week 4 – OFDM Symbol Alignment and Stream-to-Vector Conversion

## 1. Objective
The objective of Week 4 was to understand how precise OFDM symbol alignment is performed after frame detection and frequency offset correction, as well as how samples are prepared for the frequency-domain processing stages.

Following the project guide and Section 2.4 of the reference article [1], the main questions studied were:
- How is symbol alignment done (algorithm logic)?
- Why is matched filtering used for symbol alignment but not for frame detection?
- How is Equation 6 implemented in the source code?
- Why are 64 samples added in Expression 7?
- What does the `Stream to Vector` block do?

---

## 2. Role of Symbol Alignment in the Receiver Chain
In IEEE 802.11a/g/p, each OFDM symbol spans **80 samples**, consisting of **16 samples of cyclic prefix (CP)** and **64 data samples**.

After `WiFi Sync Short` detects a candidate frame and `WiFi Sync Long` compensates for the carrier frequency offset, the receiver must determine the exact sample index where the OFDM data symbols begin. This task is also performed inside the `WiFi Sync Long` (`OFDM Sync Long`) block.

Once the exact starting index is found, the block:
1. Removes the 16-sample cyclic prefix from each 80-sample OFDM symbol.
2. Extracts the 64 useful time-domain data samples per symbol.
3. Attaches a stream tag (`wifi_start`) to the first sample of the frame so downstream blocks know where the packet begins.

---

## 3. Symbol Alignment Algorithm Logic (Section 2.4)
Symbol alignment relies on the **Long Training Field (LTF)**, which is composed of a known **64-sample sequence** repeated **2.5 times** (160 samples in total, including a 32-sample guard interval followed by two 64-sample identical sequences).

Because the exact LTF waveform is known at the receiver, `WiFi Sync Long` performs **matched filtering** (cross-correlation) between the incoming frequency-corrected sample stream $s$ and the known 64-sample LTF pattern $LT$:

$$N_p = \underset{n \in \{0, \dots, N_{\text{preamble}}\}}{\arg\max_3} \sum_{k=0}^{63} s[n+k] \, \overline{LT}[k] \quad \text{(Equation 6)}$$

where:
- $N_{\text{preamble}}$ corresponds to the combined search window covering the short and long preambles (`Sync Length` = 320 samples in our current flowgraph);
- $\overline{LT}[k]$ is the complex conjugate of the known 64-sample LTF reference sequence;
- $\arg\max_3$ returns the indices of the **three highest correlation peaks** within the search window.

As shown in Figure 3 of the reference article, correlating with the known LTF produces two very sharp, dominant peaks separated by 64 samples (corresponding to the two full repetitions of the LTF), plus a smaller third peak. Using these peak positions, the block locates the end of the preamble and the exact start of the first OFDM symbol ($n_p$).

Once $n_p$ is determined, the cyclic prefix is discarded by subsetting the stream into 64-sample blocks (skipping the first 16 samples of every 80-sample symbol):

$$s \leftarrow \big(\underbrace{s[n_p + 16], \dots, s[n_p + 79]}_{\text{first symbol}}, \, \underbrace{s[n_p + 80 + 16], \dots}_{\text{second symbol}}\big) \quad \text{(Equation 8)}$$

In our current implementation, the first extracted OFDM symbol corresponds to the **SIGNAL field**, followed by the DATA symbols.

---

## 4. Why Matched Filtering Is Used for Symbol Alignment Instead of Frame Detection

Although matched filtering provides high timing accuracy when a known sequence is available, it is more computationally expensive than the autocorrelation method used for initial frame detection.

| Stage | Block | Method | Main Objective |
| :--- | :--- | :--- | :--- |
| **Frame Detection** | `WiFi Sync Short` | Autocorrelation | Detect the presence of a possible Wi-Fi frame with low computational complexity. |
| **Symbol Alignment** | `WiFi Sync Long` | Matched filtering with the known LTF | Determine the OFDM symbol boundary with sample-level precision. |

During **frame detection**, the receiver must continuously process the incoming sample stream. The periodicity of the Short Training Field can therefore be exploited using autocorrelation, which provides an efficient way of detecting a possible frame.

During **symbol alignment**, a candidate frame has already been detected by `WiFi Sync Short`. `WiFi Sync Long` can therefore process the limited synchronization window and correlate it with the known LTF sequence.

The additional computational cost of matched filtering is acceptable at this stage and provides the timing precision required to correctly position the FFT window.
---

## 5. Code Implementation of Equation 6 (`sync_long.cc`)

Equation 6 is implemented in the `WiFi Sync Long` source code using the known Long Training Field sequence.

The received samples are correlated with the known LTF reference over the synchronization window. When the received samples match the expected LTF sequence, the magnitude of the correlation becomes large and produces correlation peaks.

The implementation searches these peaks and uses their relative positions to identify the repeated LTF structure. In particular, the two complete LTF repetitions are separated by approximately **64 samples**.

Their positions are then used to determine the end of the preamble and consequently the beginning of the OFDM symbols.

Therefore, the implementation follows the same principle as Equation 6:

**received samples → correlation with the known LTF → detection of correlation peaks → precise symbol timing**
---

## 6. Why 64 Is Added in Expression 7
Expression 7 defines the starting sample index of the first OFDM symbol after the preamble as:

$$n_p = \max(N_p) + 64 \quad \text{(Equation 7)}$$

The reason for adding **64** is directly related to the structure of the Long Training Field and the output of the matched filter:
- The matched filter correlates a **64-sample** reference template ($LT[0 \dots 63]$) against the incoming stream $s[n \dots n+63]$.
- Therefore, a correlation peak at index $n$ indicates the **beginning** of that 64-sample LTF repetition, not its end.
- As illustrated in Figure 3 of the article, the latest dominant peak ($\max(N_p)$) aligns with the start of the **second 64-sample LTF repetition**, which is located **64 samples before the end of the long training sequence**.
- Adding **64** advances the sample index from the start of that final LTF repetition to the exact end of the preamble, which corresponds to the **first sample of the following OFDM symbol** (specifically, the first sample of its 16-sample cyclic prefix, as seen in Equation 8 where data extraction begins at $n_p + 16$).

---

## 7. Role of the `Stream to Vector` Block
In the GNU Radio Companion flowgraph (Figure 1), the `Stream to Vector` block is placed immediately between `WiFi Sync Long` (`OFDM Sync Long`) and the `FFT` block, configured with:
- **Num Items = 64**

Its purpose is purely structural data formatting:
- **Input:** A continuous **stream** of individual complex scalar samples (`gr_complex`) coming out of `WiFi Sync Long`, where the cyclic prefixes have already been stripped and every consecutive group of 64 samples represents one aligned OFDM symbol.
- **Output:** Fixed-size **vectors** of **64 complex elements** (`gr_complex[64]`).

This conversion is required because GNU Radio processes sample-by-sample streams by default, whereas the **64-point FFT block** (`FFT Size: 64`) operates on complete blocks of 64 time-domain samples simultaneously in order to transform each OFDM symbol into its 64 frequency-domain subcarriers.

---

## 8. Experimental Verification

### 8.1 Stream Tags Verification

To practically observe the output of `WiFi Sync Long`, a temporary debugging test was performed in GNU Radio Companion.

- **Test Setup:** The output of `WiFi Sync Long` was temporarily connected to a `QT GUI Time Sink` to inspect the time-domain data flow and tag events.

- **Observation:** As shown in the Time Sink, **`wifi_start` stream tags** are present at the output of `WiFi Sync Long`. These tags indicate the beginning of synchronized frames for the following receiver blocks.

<div align="center">
<img width="800" alt="Captura de pantalla (88)" src="https://github.com/user-attachments/assets/2e453e5b-c2e0-4f43-86ed-f3fe2d5d6dc1" />
</div>

- **Conclusion:** This test confirms that `WiFi Sync Long` outputs a synchronized sample stream and provides `wifi_start` tags that can be used by the downstream processing stages. The precise symbol alignment itself is obtained from the LTF matched-filtering algorithm described in the previous sections.
---


### 8.2 Experimental Verification of the LTF Matched Filter

To complement the observation of the `wifi_start` tags, the matched-filtering operation used for symbol alignment was also verified offline.

The experiment was performed using `Sample1_20MHz_Channel36.bin`, with the first **2,000,000 complex samples**, consistently with the input segment used in our previous parameter studies.

The 64-sample `LONG` reference sequence was extracted from the `sync_long.cc` source code and correlated with the received samples. The magnitude of the matched-filter output was then normalized for visualization.

<div align="center">
<img width="800" alt="LTF matched-filter output" src="https://github.com/user-attachments/assets/5baf9a9c-a322-496a-b078-1722b059f6dd" />
</div>

<p align="center">
Figure – Normalized LTF matched-filter output. The two dominant peaks are separated by 64 samples.
</p>
</div>

Two dominant correlation peaks are clearly visible:

| Parameter | Result |
| :--- | :--- |
| First LTF peak | 1,249,494 |
| Second LTF peak | 1,249,558 |
| Peak spacing | **64 samples** |
| Normalized amplitude – Peak 1 | 0.984 |
| Normalized amplitude – Peak 2 | 1.000 |

The two dominant peaks are separated by exactly **64 samples**, which corresponds to the repetition period of the two complete Long Training Symbols.

The correlation is much stronger at these two positions than in the surrounding samples. This illustrates why the known LTF can be used to obtain precise symbol timing: when the received samples align with the known training sequence, the matched-filter output produces a strong peak.

This experimental result is therefore consistent with the matched-filtering principle described by Equation 6 and with the symbol-alignment mechanism implemented in `WiFi Sync Long`.

## 9. Summary and Relation with Next Weeks
During Week 4, the symbol alignment stage of the IEEE 802.11 OFDM receiver was studied:
- **Symbol alignment** uses the known 64-sample LTF sequence to perform matched filtering (Equation 6) and locate the exact boundary between the preamble and the OFDM symbols.
- **Matched filtering** is reserved for symbol alignment rather than frame detection because running a multi-tap correlation continuously at 20 Msps is too expensive computationally, whereas running it on the gated window after `WiFi Sync Short` provides the sample-level precision needed for the FFT.
- **Adding 64** in Equation 7 moves the index from the start of the last 64-sample LTF repetition to the exact beginning of the first OFDM symbol, allowing Equation 8 to discard the 16-sample cyclic prefix.
- **`Stream to Vector` (64)** packs the aligned scalar samples into 64-element vectors so the **FFT** block can transform each symbol into the frequency domain for subsequent phase offset correction and channel equalization (studied in the next stages).

## References
[1] B. Bloessl, M. Segata, C. Sommer and F. Dressler, *"An IEEE 802.11a/g/p OFDM Receiver for GNU Radio,"* SRIF 2013, Section 2.2 & Section 2.4.  
[2] A. Aguiar, *"Guide to Work through the 802.11a Receiver Article,"* Digital Communications – SDR Project.  
[3] `gr-ieee802-11`, GNU Radio implementation (`lib/sync_long.cc`).