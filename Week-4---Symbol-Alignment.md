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
Although matched filtering is more robust and accurate for identifying a known sequence, it is **not** used during the initial frame detection stage (`WiFi Sync Short`). The choice between autocorrelation and matched filtering represents a trade-off between **computational complexity** and **timing precision**:

| Stage | Block | Method | Complex Multiplications / Sample | Reason |
| :--- | :--- | :--- | :--- | :--- |
| **Frame Detection** | `WiFi Sync Short` | Autocorrelation (lag 16) | **1** | Must process the continuous USRP sample stream at full rate (up to 20 Msps) in real time without buffer overruns. |
| **Symbol Alignment** | `WiFi Sync Long` | Matched Filtering (64-tap LTF) | **16** (or 64 in full LTF correlation) | Operates only on a bounded subset of samples gated by `Sync Short`, where high sample-level accuracy is required to position the FFT window. |

- **During Frame Detection**, the receiver runs continuously on every incoming sample from the SDR front-end. Performing a 16-tap (or 64-tap) matched filter on every single sample at 20 Msps would impose a heavy computational load. Autocorrelation exploits the 16-sample periodicity of the STF using only **one complex multiplication per input sample** (updated via moving averages), which is fast enough for real-time operation.
- **During Symbol Alignment**, `WiFi Sync Short` acts as a valve and only forwards a fixed window of samples when a frame plateau is detected. Since `WiFi Sync Long` processes significantly fewer data—and because placing the FFT window requires exact sample-level accuracy—matched filtering becomes both computationally feasible and necessary.

---

## 5. Code Implementation of Equation 6 (`sync_long.cc`)
Equation 6 is implemented inside the `sync_long_impl` block (within `general_work` / `search_frame_start`):

1. **Matched Filter / Cross-Correlation:** The block holds the known 64-sample complex conjugate LTF sequence (`LONG` / matched filter taps). Rather than computing scalar loops manually, it uses GNU Radio's **FIR filter / VOLK** vectorized routines (`volk_32fc_x2_dot_prod_32fc` or `fir_filter_ccc`) to compute the inner product $\sum_{k=0}^{63} s[n+k]\overline{LT}[k]$ across the synchronization window (`d_sync_length` = 320 samples) using SIMD instructions.
2. **Magnitude and Peak Search (`arg max 3`):** For each sample index $n$ in the search window, the complex correlation magnitude is computed and stored in a list/vector of correlation results (`cor`). The algorithm then sorts or scans these correlation values to find the **three strongest local peaks** ($N_p$) and checks their relative spacing (verifying that the dominant peaks are separated by 64 samples) to confirm valid LTF detection and determine the exact frame start offset.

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
## 8. Experimental Verification of Symbol Alignment and Stream Tags
To practically verify the theoretical operation of symbol alignment and observe how `WiFi Sync Long` marks the start of each frame, a temporary debugging test was performed in GNU Radio Companion[cite: 9].

- **Test Setup:** The output of `WiFi Sync Long` was temporarily connected to a `QT GUI Time Sink` to inspect the time-domain data flow and tag events[cite: 9].
- **Observation:** As shown in our receiver's time sink output, the block successfully inserts **`wifi_start` stream tags** (marked by triangular indicators and text markers) at the exact sample index where each frame's symbol alignment is resolved and the packet begins[cite: 9].

<img width="1920" height="1080" alt="Captura de pantalla (88)" src="https://github.com/user-attachments/assets/2e453e5b-c2e0-4f43-86ed-f3fe2d5d6dc1" />


- **Conclusion:** This practical test confirms that `WiFi Sync Long` successfully executes its core role: identifying precise frame boundaries using the Long Training Field, removing timing ambiguity, and annotating the sample stream so that downstream blocks can properly synchronize and process incoming OFDM symbols[cite: 4, 9].

---

## 9. Summary and Relation with Next Weeks
During Week 4, the symbol alignment stage of the IEEE 802.11 OFDM receiver was studied:
- **Symbol alignment** uses the known 64-sample LTF sequence to perform matched filtering (Equation 6) and locate the exact boundary between the preamble and the OFDM symbols[cite: 4].
- **Matched filtering** is reserved for symbol alignment rather than frame detection because running a multi-tap correlation continuously at 20 Msps is too expensive computationally, whereas running it on the gated window after `WiFi Sync Short` provides the sample-level precision needed for the FFT[cite: 3, 4].
- **Adding 64** in Equation 7 moves the index from the start of the last 64-sample LTF repetition to the exact beginning of the first OFDM symbol, allowing Equation 8 to discard the 16-sample cyclic prefix[cite: 4].
- **`Stream to Vector` (64)** packs the aligned scalar samples into 64-element vectors so the **FFT** block can transform each symbol into the frequency domain for subsequent phase offset correction and channel equalization (studied in the next stages)[cite: 2, 4].

## References
[1] B. Bloessl, M. Segata, C. Sommer and F. Dressler, *"An IEEE 802.11a/g/p OFDM Receiver for GNU Radio,"* SRIF 2013, Section 2.2 & Section 2.4[cite: 1, 3, 4].  
[2] A. Aguiar, *"Guide to Work through the 802.11a Receiver Article,"* Digital Communications – SDR Project.  
[3] `gr-ieee802-11`, GNU Radio implementation (`lib/sync_long.cc`).