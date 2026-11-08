# Week 1 – Frame Detection

## 1. Objective

The objective of Week 1 was to understand the main parameters of the IEEE 802.11a OFDM system and to implement the first stage of the receiver: **frame detection**.

The frame detector described in the reference article uses the periodic structure of the IEEE 802.11a Short Training Field (STF). The implementation was reproduced in GNU Radio and the influence of the averaging window size $N_{Win}$ was experimentally studied. The same window size is used for both the autocorrelation and the received-power calculation.


## 2. IEEE 802.11a OFDM parameters

The main parameters used by the receiver are:

| Parameter | Value |
| --- | --- |
| Channel bandwidth | 20 MHz |
| Sampling rate | 20 MS/s |
| FFT/IFFT size | 64 |
| Subcarrier spacing | 312.5 kHz |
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

The unused subcarriers correspond to the DC subcarrier and guard subcarriers at the edges of the OFDM spectrum.

### Short Training Field

Each IEEE 802.11a frame starts with a Short Training Field (STF). The STF contains a **16-sample pattern repeated 10 times**.

At a sampling rate of 20 MS/s:

- one sample lasts 50 ns;
- one 16-sample repetition lasts 0.8 µs;
- the complete 160-sample STF lasts 8 µs.

This periodicity is the property used by the frame detection algorithm.



## 3. Stream tags

GNU Radio processes the received signal as a continuous stream of samples. **Stream tags** allow metadata to be attached to specific positions of this stream.

In the receiver described in the article, stream tags are used to indicate the **start of an OFDM frame** and, at later stages, information such as the **frame length and encoding scheme**.

This allows synchronization and frame information to travel through the receiver together with the sample stream.

A stream tag is not transmitted on a separate signal path. It is attached to a specific sample position in the GNU Radio stream and propagates through the receiver together with the samples.

In this receiver, the first important tag marks the detected start of a frame. In our implementation, this can later be observed at the output of `WiFi Sync Short` as a `wifi_start` tag. Further tags carrying information such as frame length and encoding are introduced later in the decoding chain.



## 4. Frame detection principle

The first task of the receiver is to determine when an IEEE 802.11a frame begins.

Because the STF repeats every 16 samples, a sample received during the STF should be strongly correlated with the sample received 16 samples later.

The receiver calculates the autocorrelation:

$$
a[n] = \sum_{k=0}^{N_{Win}-1} s[n+k]s^*[n+k+16]
$$

where:

- $s[n]$ is the received complex signal;
- $s^*[n]$ is its complex conjugate;
- 16 is the repetition period of the STF;
- $N_{Win}$ is the autocorrelation window size.

During the STF, the sequences separated by 16 samples are similar, so the magnitude of the autocorrelation becomes high.

The received power is calculated over the same window:

$$
p[n] = \sum_{k=0}^{N_{Win}-1} |s[n+k]|^2
$$

The normalized autocorrelation coefficient is then:

$$
c[n] = \frac{|a[n]|}{p[n]}
$$

Normalizing by the received power makes the detector less dependent on the absolute amplitude of the received signal.

When an IEEE 802.11a STF is present, $c[n]$ presents a characteristic **high plateau**, similar to Figure 2 of the reference article.



## 5. GNU Radio implementation

The frame detector was reconstructed in GNU Radio using standard processing blocks.

### Autocorrelation branch

The input complex signal is divided into two paths:

1. One path is used directly.
2. The second path is delayed by **16 samples**.
3. The delayed signal is complex conjugated.
4. Both signals are multiplied.
5. A Decimating FIR Filter with taps `[1]*window_size` performs the moving sum over $N_{Win}$.
6. `Complex to Mag` calculates the magnitude of the autocorrelation.

This branch implements the numerator of the normalized autocorrelation coefficient.

### Power branch

A second branch calculates the received signal power:

1. `Complex to Mag^2` calculates the instantaneous power.
2. A Decimating FIR Filter with taps `[1]*window_size` performs the moving sum over $N_{Win}$.

Finally, the `Divide` block calculates the normalized autocorrelation coefficient $c[n]$.

The result is displayed using a QT GUI Time Sink.

For these experiments, recorded complex I/Q samples were read using a File Source. A Throttle block was configured at **20 MS/s** for offline processing.



## 6. Window size experiment

The article explains that the summation over $N_{Win}$ acts as a moving average. The authors experimented with different window sizes and found **$N_{Win}=48$** to work well.

To study the influence of this parameter, three values were tested using the same input signal:

- $N_{Win}=32$
- $N_{Win}=48$
- $N_{Win}=64$

Only the window size was changed between the experiments.

### NWin = 32

With a window of 32 samples, the characteristic autocorrelation plateau is visible, but the output contains more variations.

The shorter averaging window reacts more rapidly to changes in the signal, but provides less smoothing.

### NWin = 48

With a window of 48 samples, the plateau remains clearly visible while the output is smoother than with $N_{Win}=32$.

This value provides a good compromise between smoothing and preservation of the frame-detection plateau. It is also the value reported by the authors of the reference article as working well.

### NWin = 64

With a window of 64 samples, the output is smoother because more samples are included in each calculation.

However, the larger window performs stronger averaging and therefore reduces the temporal responsiveness of the detector.



## 7. Analysis of results

The experiments show the trade-off introduced by the window size.

| Window size | Observation | Interpretation |
| --- | --- | --- |
| 32 | Plateau visible but more variable | Less averaging and faster response |
| 48 | Clear and relatively smooth plateau | Good compromise |
| 64 | Smoother response | More averaging and lower temporal responsiveness |

Increasing $N_{Win}$ averages the correlation over more samples. This reduces short-term variations and makes the output smoother.

A smaller window gives a more responsive detector but produces a less stable autocorrelation coefficient.

For our receiver, **$N_{Win}=48$** was retained as the reference configuration because it produced a clear plateau while maintaining reasonable responsiveness. This is also consistent with the value reported in the reference article.

The experiment therefore reproduces the expected behavior of the frame detector and shows why the window size is an important parameter.



## 8. Conclusion

During Week 1, the first stage of the IEEE 802.11a receiver was implemented and studied.

The periodicity of the Short Training Field allows the beginning of a frame to be identified using an autocorrelation with a **16-sample delay**. Normalizing this autocorrelation by the received power produces a characteristic plateau when an STF is present.

The influence of the averaging window was tested experimentally with $N_{Win}=32$, $N_{Win}=48$, and $N_{Win}=64$. The results showed the expected compromise between responsiveness and smoothing, and **$N_{Win}=48$** was retained for the following stages of the receiver.

This frame-detection metric is used in Week 2 by the `WiFi Sync Short` block to automatically detect the autocorrelation plateau and control which samples are forwarded to the rest of the receiver.