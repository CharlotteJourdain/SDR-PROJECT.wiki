# Week 1 – Frame Detection

## 1. Objectives

The objectives of Week 1 were to understand the main parameters of the IEEE 802.11a OFDM physical layer and to study the first stage of the receiver: **frame detection**.

The work focused on:

- identifying the main IEEE 802.11a OFDM parameters;
- understanding the structure of the frame preamble;
- understanding the role of stream tags in GNU Radio;
- reproducing the frame-detection algorithm described in Section 2.2 of the reference article;
- identifying the blocks responsible for the autocorrelation and power calculations;
- reproducing the characteristic autocorrelation plateau shown in Figure 2 of the article;
- studying the influence of the averaging window $N_{Win}$;
- comparing the equations presented in the article with the GNU Radio receiver implementation.

The frame detector exploits the periodic structure of the IEEE 802.11a **Short Training Field (STF)**. During the first experiments, the equations from the article were reproduced directly. A difference between the article and the GNU Radio implementation was then identified and experimentally investigated.

---

## 2. IEEE 802.11a OFDM parameters

IEEE 802.11a uses Orthogonal Frequency Division Multiplexing (OFDM). Instead of transmitting all the information on a single carrier, the available bandwidth is divided into several orthogonal subcarriers.

The main parameters relevant to the receiver are summarized below.

| Parameter | Value |
| --- | --- |
| Channel bandwidth | 20 MHz |
| Sampling rate $f_s$ | 20 MS/s |
| FFT/IFFT size | 64 |
| Subcarrier spacing $\Delta f$ | 312.5 kHz |
| Used subcarriers | 52 |
| Data subcarriers | 48 |
| Pilot subcarriers | 4 |
| Unused subcarriers | 12 |
| Useful OFDM symbol duration | 3.2 µs |
| Cyclic prefix duration | 0.8 µs |
| Total OFDM symbol duration | 4 µs |
| Useful samples per OFDM symbol | 64 |
| Cyclic prefix | 16 samples |
| Total samples per OFDM symbol | 80 |

The subcarrier spacing can be obtained from:

$$
\Delta f = \frac{f_s}{N_{FFT}}
$$

with:

$$
f_s = 20\text{ MHz}
$$

and:

$$
N_{FFT}=64
$$

which gives:

$$
\Delta f = \frac{20\times10^6}{64}=312.5\text{ kHz}
$$

The useful duration of one OFDM symbol is therefore:

$$
T_{FFT}=\frac{1}{\Delta f}=3.2\ \mu s
$$

A cyclic prefix of 16 samples is added before the 64 useful samples:

$$
T_{CP}=\frac{16}{20\times10^6}=0.8\ \mu s
$$

Therefore, a complete OFDM symbol contains:

$$
64+16=80\text{ samples}
$$

and lasts:

$$
T_{symbol}=3.2+0.8=4\ \mu s
$$

---

## 3. Used and unused subcarriers

Among the 64 FFT positions, only 52 subcarriers carry a signal.

They are distributed as follows:

| Type | Number | Subcarrier indices $k$ | Function |
| --- | ---: | --- | --- |
| Data | 48 | Between -26 and +26, excluding pilots and DC | Carry the transmitted information |
| Pilots | 4 | -21, -7, +7, +21 | Used as phase references |
| DC | 1 | 0 | Not transmitted |
| Guard subcarriers | 11 | -32 to -27 and +27 to +31 | Protect the edges of the channel |

This gives:

$$
48+4=52
$$

used subcarriers and:

$$
64-52=12
$$

unused subcarriers.

### Why are some subcarriers unused?

The subcarrier at $k=0$ corresponds to **DC**. It is left unused because direct-conversion radio hardware can introduce DC offsets and local oscillator leakage around zero frequency.

The subcarriers located at the edges of the spectrum are also left unused. These **guard subcarriers** provide spectral separation from adjacent channels and help the transmitted signal satisfy the required spectral mask.

The four pilot subcarriers do not carry normal payload data. They contain known reference symbols that will later be used by the receiver for synchronization and phase correction.

---

## 4. IEEE 802.11a preamble

Before the data symbols, an IEEE 802.11a frame contains training sequences that allow the receiver to detect and synchronize with the incoming frame.

Two important parts are used in the receiver:

| Sequence | Structure | Length | Duration | Main role |
| --- | --- | ---: | ---: | --- |
| Short Training Field (STF) | 16-sample pattern repeated 10 times | 160 samples | 8 µs | Frame detection and coarse synchronization |
| Long Training Field (LTF) | 64-sample pattern repeated 2.5 times | 160 samples | 8 µs | Precise synchronization and channel-related processing |

### 4.1 Short Training Field

The STF is particularly important during Week 1.

It consists of a **16-sample pattern repeated 10 times**.

At 20 MS/s, one sample lasts:

$$
T_s=\frac{1}{20\times10^6}=50\text{ ns}
$$

Therefore, one repetition lasts:

$$
16\times50\text{ ns}=0.8\ \mu s
$$

and the complete STF lasts:

$$
10\times0.8\ \mu s=8\ \mu s
$$

The important property for frame detection is therefore:

$$
s[n]\approx s[n+16]
$$

during the STF.

The receiver exploits this periodicity by comparing the incoming signal with a delayed version of itself.

---

## 5. GNU Radio stream tags and message passing

### 5.1 Stream tags

GNU Radio normally processes signals as continuous streams of samples. However, a receiver also needs to transport information that is associated with particular positions in the stream.

**Stream tags** provide this functionality.

A stream tag:

- is associated with a specific sample position;
- contains metadata represented by a key and a value;
- propagates through compatible GNU Radio blocks with the sample stream.

This is useful for synchronization because the receiver can mark the exact position corresponding to the beginning of a detected frame.

In the IEEE 802.11 receiver, a `wifi_start` tag is used during the synchronization process to identify the beginning of a frame. Later stages also use tags containing information such as frame length and encoding.

### 5.2 Stream tags vs. messages

GNU Radio also supports asynchronous **message passing**.

The main difference is that a stream tag is associated with a particular position in a sample stream, while a message represents information independently of a specific sample position.

| Stream tags | Messages |
| --- | --- |
| Attached to a particular sample position | Not attached to a sample |
| Travel with the stream | Transmitted asynchronously |
| Useful for synchronization | Useful for packet-level information |
| Example: frame start | Example: decoded packet |

For frame synchronization, tags are particularly useful because the receiver needs to know the **exact sample position** at which a frame or OFDM symbol begins.

---

## 6. Frame detection principle

The first task of the receiver is to determine whether an IEEE 802.11 frame is present in the incoming sample stream.

The algorithm described in Section 2.2 of the reference article exploits the 16-sample periodicity of the STF.

### 6.1 Autocorrelation

The autocorrelation is calculated with a lag of 16 samples:

$$
a[n]=
\sum_{k=0}^{N_{Win}-1}
s[n+k]s^*[n+k+16]
$$

where:

- $s[n]$ is the received complex I/Q sample;
- $s^*[n]$ is its complex conjugate;
- 16 is the repetition period of the STF;
- $N_{Win}$ is the length of the moving window.

During the STF:

$$
s[n+k]\approx s[n+k+16]
$$

so the products inside the sum have similar phases and add constructively.

The magnitude:

$$
|a[n]|
$$

therefore becomes large.

Outside the STF, the samples separated by 16 positions are generally much less correlated and the terms tend to cancel.

---

## 7. Power normalization

Using only the magnitude of the autocorrelation would make the detector dependent on the absolute amplitude of the received signal.

For example, a strong received signal would naturally produce a larger autocorrelation than a weak signal.

The article therefore calculates the received power:

$$
p[n]=
\sum_{k=0}^{N_{Win}-1}
|s[n+k]|^2
$$

and defines the normalized autocorrelation coefficient:

$$
c[n]=\frac{|a[n]|}{p[n]}
$$

This normalization makes the detection metric less dependent on the absolute received power.

When the STF is present, the normalized coefficient produces a characteristic **high plateau**. This is the behavior shown in Figure 2 of the reference article.

---

## 8. GNU Radio implementation of the detector

The equations were reconstructed using standard GNU Radio blocks.

[PASTE FLOWGRAPH IMAGE HERE]

### 8.1 Autocorrelation branch

The autocorrelation branch contains:

`Delay (16) → Complex Conjugate → Multiply → Decimating FIR Filter → Complex to Mag`

The role of each block is:

**Delay – 16 samples**

Creates the delayed signal:

$$
s[n+16]
$$

The delay corresponds directly to the 16-sample periodicity of the STF.

**Complex Conjugate**

Calculates the complex conjugate required by the autocorrelation.

**Multiply**

Multiplies the original signal by the conjugated delayed signal.

This corresponds to the terms:

$$
s[n+k]s^*[n+k+16]
$$

in the autocorrelation equation.

**Decimating FIR Filter**

The filter uses:

`Decimation = 1`

and initially:

`Taps = [1]*window_size`

The taps are all equal to 1, so the block performs a moving sum over the selected window.

With:

`window_size = 48`

the filter sums 48 consecutive correlation terms.

**Complex to Mag**

The autocorrelation is complex. This block calculates:

$$
|a[n]|
$$

which is required in the numerator of the normalized coefficient.

---

### 8.2 Power branch

The second branch calculates the received power.

It contains:

`Complex to Mag^2 → Decimating FIR Filter`

**Complex to Mag^2**

Calculates the instantaneous power:

$$
|s[n]|^2
$$

**Decimating FIR Filter**

For the initial reproduction of the article, the filter uses:

`Taps = [1]*window_size`

This performs the moving power sum.

---

### 8.3 Normalization

The outputs of both branches are connected to a `Divide` block:

- input 0: $|a[n]|$
- input 1: $p[n]$

The output is therefore:

$$
c[n]=\frac{|a[n]|}{p[n]}
$$

A `QT GUI Time Sink` is used to visualize this coefficient.

The experiments use recorded complex I/Q samples from a `File Source`. A `Throttle` block limits offline processing to:

$$
20\text{ MS/s}
$$

which corresponds to the IEEE 802.11a sampling rate used in this project.

---

## 9. Influence of the window size

The summation over $N_{Win}$ behaves as a moving smoothing operation.

A small window uses fewer samples and therefore responds quickly to changes, but it is more sensitive to short-term variations.

A larger window averages more samples and produces a smoother result, but transitions become slower.

The reference article reports that the authors experimented with several values and found:

$$
N_{Win}=48
$$

to work well.

Three values were tested using the **same recorded input signal**:

- $N_{Win}=32$
- $N_{Win}=48$
- $N_{Win}=64$

For these experiments, the same value of $N_{Win}$ was used for the autocorrelation and power calculations, reproducing Equations (1) and (2) of the article.

Only the window size was changed between experiments.

---

### 9.1 $N_{Win}=32$

<img width="1341" height="740" alt="NWin32" src="https://github.com/user-attachments/assets/80117a68-d6b4-4ac6-94aa-90e4c7f13e4f" />


The characteristic STF plateau is clearly visible.

However, compared with the larger windows, the coefficient presents more short-term variations. This is expected because only 32 samples contribute to each moving sum.

The advantage is that the detector reacts more rapidly when the signal enters or leaves the STF.

Therefore, a shorter window provides:

- faster temporal response;
- less smoothing;
- greater variability of the detection metric.

---

### 9.2 $N_{Win}=48$

<img width="1346" height="744" alt="NWin48" src="https://github.com/user-attachments/assets/24b6b893-ad0b-4954-9e75-2a99facbdf7e" />

With $N_{Win}=48$, the plateau remains clearly identifiable while the coefficient is smoother than for $N_{Win}=32$.

The transitions remain sufficiently fast while short-term fluctuations are reduced.

This represents a good compromise between:

- stability of the detection metric;
- temporal responsiveness.

This result is consistent with the reference article, whose authors also report that a window of 48 samples works well.

For this reason:

$$
\boxed{N_{Win}=48}
$$

was selected as the reference value for the following stages.

---

### 9.3 $N_{Win}=64$

<img width="1338" height="738" alt="NWin64" src="https://github.com/user-attachments/assets/484fe9e8-0357-4f73-b672-14ef3e7e78df" />

With $N_{Win}=64$, more samples contribute to each moving sum.

The output is consequently smoother, but the beginning and end of the plateau become less abrupt because the window needs more samples to fully move from one signal region to another.

The larger window therefore provides:

- stronger smoothing;
- lower short-term variability;
- slower temporal response.

---

### 9.4 Comparison of the three windows

| $N_{Win}$ | Observation | Main effect |
| ---: | --- | --- |
| 32 | Plateau visible but more variable | Faster response, less smoothing |
| 48 | Clear and relatively stable plateau | Good compromise |
| 64 | Smoother output and slower transitions | More smoothing, slower response |

The experiments demonstrate the expected trade-off.

Increasing $N_{Win}$ improves the stability of the metric because more samples are averaged. However, this also increases the time required for the window to react to a change in the incoming signal.

The value:

$$
N_{Win}=48
$$

was therefore retained.

---

## 10. Difference between the article and the GNU Radio implementation

An important difference was identified when comparing the equations in the original article with the GNU Radio receiver implementation.

### 10.1 Configuration described by the article

In Equations (1) and (2), the article uses the same $N_{Win}$ for both calculations:

$$
a[n]=
\sum_{k=0}^{N_{Win}-1}
s[n+k]s^*[n+k+16]
$$

and:

$$
p[n]=
\sum_{k=0}^{N_{Win}-1}
|s[n+k]|^2
$$

Therefore, with:

$$
N_{Win}=48
$$

the configuration is:

$$
N_{corr}=48
$$

$$
N_{power}=48
$$

During a strongly periodic STF, the two sums have comparable magnitudes, which explains why the normalized coefficient presents a plateau close to:

$$
c[n]\approx1
$$

This is the configuration used for the previous $N_{Win}$ experiments.

---

### 10.2 Configuration used by the GNU Radio implementation

The reference GNU Radio implementation does not use exactly the same window length for the two branches.

The autocorrelation branch uses:

`window_size`

while the power branch uses:

`window_size + 16`

With:

`window_size = 48`

this gives:

$$
N_{corr}=48
$$

and:

$$
N_{power}=48+16=64
$$

The power FIR filter in our flowgraph was therefore changed from:

`[1]*window_size`

to:

`[1]*(window_size+16)`

while the autocorrelation branch remained:

`[1]*window_size`

No other parameter was changed for this comparison.

---

## 11. Experimental comparison: 48/48 vs. 48/64

The 48/64 configuration was then tested using the same input signal.

<img width="790" height="462" alt="NWin48_64" src="https://github.com/user-attachments/assets/27b88d9d-13a5-4cef-8b95-8d8a9de67a90" />

A clear STF plateau is still observed, but its amplitude is now approximately:

$$
c[n]\approx0.72-0.74
$$

instead of approximately 1.

This result can be understood from the different lengths of the two sums.

For a periodic signal with approximately constant power $P$, the autocorrelation numerator contains approximately 48 contributions:

$$
|a[n]|\approx48P
$$

while the power denominator contains approximately 64 contributions:

$$
p[n]\approx64P
$$

The normalized coefficient is therefore expected to be approximately:

$$
c[n]\approx\frac{48P}{64P}
$$

which gives:

$$
\boxed{c[n]\approx\frac{48}{64}=0.75}
$$

Experimentally, a plateau around 0.72–0.74 was observed, which is close to the theoretical estimate of 0.75.

This is an important result: the lower plateau is **not evidence of a weaker or incorrectly detected STF**. It is a consequence of the different window lengths used in the normalization.

---

## 12. Article vs. implementation

The two configurations can therefore be summarized as follows:

| | Original article | GNU Radio implementation |
| --- | ---: | ---: |
| Autocorrelation window | 48 | 48 |
| Power window | 48 | 64 |
| Power-window expression | `window_size` | `window_size + 16` |
| Observed/expected STF plateau | ≈ 1 | ≈ 0.73–0.75 |

This comparison is important because the next block, `WiFi Sync Short`, makes a detection decision using this normalized autocorrelation coefficient.

A threshold that is meaningful for a plateau close to 1 cannot automatically be interpreted in the same way when the plateau is around 0.75.

The GNU Radio reference receiver uses a detection sensitivity around 0.56. The influence of this threshold will not be assumed from Week 1 results: it will be experimentally studied in **Week 2**.

For the following receiver experiments, the configuration retained is therefore:

`window_size = 48`

Autocorrelation:

`[1]*window_size`

Power:

`[1]*(window_size+16)`

corresponding to:

$$
\boxed{48/64}
$$

---

## 13. Main observations

The main results obtained during Week 1 are:

1. The IEEE 802.11a STF contains a 16-sample periodic pattern, allowing frame detection using autocorrelation with a lag of 16 samples.

2. Normalizing the autocorrelation by the received power makes the detection metric less dependent on the absolute signal amplitude.

3. The window size $N_{Win}$ introduces a trade-off between smoothing and temporal responsiveness.

4. $N_{Win}=32$ gives a faster but more variable response.

5. $N_{Win}=64$ gives a smoother but slower response.

6. $N_{Win}=48$ provides a good compromise and is consistent with the value reported in the reference article.

7. The original article and the GNU Radio implementation do not use exactly the same power-window configuration.

8. With 48 samples for both calculations, the STF plateau is close to 1.

9. With 48 samples for the autocorrelation and 64 for the power calculation, the plateau decreases to approximately 0.72–0.74.

10. This value is consistent with the expected ratio:

$$
\frac{48}{64}=0.75
$$

11. The 48/64 configuration is retained for the following synchronization experiments.

---

## 14. Conclusion

During Week 1, the first synchronization stage of the IEEE 802.11a receiver was studied and reproduced in GNU Radio.

The receiver exploits the periodicity of the Short Training Field by correlating the received signal with a version delayed by 16 samples. The resulting autocorrelation is normalized by the received power to obtain a metric that produces a characteristic plateau during the STF.

The influence of the averaging window was experimentally studied using $N_{Win}=32$, $48$, and $64$. The results demonstrated the expected compromise between temporal responsiveness and smoothing, with **$N_{Win}=48$ providing a good compromise**.

A comparison between the reference article and the GNU Radio implementation also revealed an important implementation detail. While the equations in the article use the same window size for autocorrelation and power estimation, the GNU Radio implementation uses `window_size + 16` for the power calculation.

For `window_size = 48`, this gives a 48-sample autocorrelation window and a 64-sample power window. The resulting plateau was measured at approximately 0.72–0.74, in agreement with the expected value of 0.75.

This analysis provides the basis for **Week 2**, where the `WiFi Sync Short` block will use this metric to automatically detect the STF. The next experiments will focus on the detection threshold, the minimum plateau requirement, and the limitations of this frame-detection approach.

---

## References

[1] B. Bloessl, M. Segata, C. Sommer and F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, 2013.

[2] B. Bloessl, *gr-ieee802-11*, reference GNU Radio IEEE 802.11a/g/p transceiver implementation.

[3] GNU Radio Documentation, *Stream Tags*.

[4] GNU Radio Documentation, *Message Passing*.