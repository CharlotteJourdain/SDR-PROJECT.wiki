# Week 2 – OFDM Sync Short

## 1. Objective

The objective of Week 2 was to understand the role of the `OFDM Sync Short` block and to study how its detection parameters influence frame detection.

According to the project guidelines, the main objectives were:

- understand what the `OFDM Sync Short` block does;
- understand the meaning of the detection threshold;
- explore the effect of changing the threshold;
- understand the limitations of the detection approach;
- demonstrate a case where the detector fails.

In our GNU Radio version, the block is called `WiFi Sync Short`.

---

## 2. Role of WiFi Sync Short

During Week 1, the frame detection metric was obtained from the normalized autocorrelation coefficient:

`c[n] = |a[n]| / p[n]`

The IEEE 802.11a Short Training Field (STF) contains a pattern that repeats every 16 samples.

Because of this periodicity, the autocorrelation becomes high during the STF. The normalized correlation therefore remains high for several consecutive samples and produces the characteristic correlation plateau used for frame detection.

`WiFi Sync Short` monitors this correlation metric and decides when a possible frame start has been detected.

The block acts as a valve:

- when no valid plateau is detected, samples are discarded;
- when a valid plateau is detected, samples are forwarded to the following receiver stages.

When a detection occurs, the block generates a stream tag with the key:

`wifi_start`

These tags were observed using a Tag Debug block named:

`sync_short_detection`

The number of `wifi_start` tags was then used to study the behavior of the detector.

---

## 3. Detection parameters

The configuration used for the Week 2 experiments was:

| Parameter | Value |
| --- | ---: |
| Autocorrelation window | 48 samples |
| Power window | 64 samples |
| Reference Threshold | 0.56 |
| Min Plateau | 2 |
| Log | Disable |
| Debug | Disable |

The autocorrelation window contains 48 samples, while the power calculation uses `window_size + 16`, corresponding to 64 samples in our implementation.

This differs from the original implementation described in the article and means that the numerical scale of the normalized correlation is also implementation-dependent.

### Threshold

The `Threshold` parameter determines how large the normalized correlation must be for a sample to satisfy the detection condition.

A low threshold makes the detector more permissive. More correlation events can satisfy the condition, increasing sensitivity but also increasing the possibility of unwanted detections.

A high threshold makes the detector more selective. Weak correlation events are rejected, but a threshold that is too high can also reject valid frame starts.

The threshold therefore creates a trade-off between sensitivity and selectivity.

### Min Plateau

A single sample above the threshold is not enough to declare a frame.

The correlation must remain above the threshold for several consecutive samples.

The reference article considers that a plateau is present when three consecutive correlation samples exceed the threshold.

In the implementation used in this project, `Min Plateau = 2` causes the detection to be triggered on the third consecutive above-threshold sample.

For this reason, `Min Plateau` was kept equal to 2 during all experiments.

Only the threshold was varied so that its influence could be studied independently.

---

## 4. Threshold experiment

The same recorded signal was processed several times while changing only the `Threshold` parameter.

All other parameters were kept unchanged:

- same recorded signal;
- same 2,000,000-sample segment;
- autocorrelation window = 48;
- power window = 64;
- Min Plateau = 2;
- same GNU Radio flowgraph.

The following threshold values were tested:

`0.20, 0.30, 0.40, 0.50, 0.56, 0.60, 0.70, 0.75, 0.80`

For every test, the number of generated `wifi_start` tags was counted.

A `wifi_start` tag indicates that `WiFi Sync Short` declared a possible frame start.

It does not necessarily mean that the corresponding frame will later be correctly synchronized and decoded. Therefore, the experiment studies the behavior of the frame detector itself rather than the final packet reception performance.

---

## 5. Results

| Threshold | `wifi_start` detections | Observation |
| ---: | ---: | --- |
| 0.20 | 3089 | Very permissive detection |
| 0.30 | 1205 | Large number of detections |
| 0.40 | 573 | Strong reduction |
| 0.50 | 502 | More stable region |
| **0.56** | **481** | **Reference configuration** |
| 0.60 | 452 | Similar behavior to 0.56 |
| 0.70 | 334 | Detection becomes restrictive |
| 0.75 | 72 | Sharp loss of detections |
| 0.80 | 0 | Complete detection failure |

The overall trend is clear:

**higher threshold → stricter detection condition → fewer `wifi_start` detections**

---

## 6. Analysis of the results

The experiment shows three main operating regions.

### Low-threshold region

For low threshold values, the detector is very permissive.

At a threshold of 0.20, 3089 detections were obtained.

Increasing the threshold to 0.30 reduced this number to 1205, and at 0.40 only 573 detections remained.

This large reduction indicates that many relatively weak correlation events satisfy the detection condition when the threshold is low.

Some may correspond to actual frame starts, while others may correspond to unwanted detections.

Therefore, a very low threshold provides high sensitivity but poor selectivity.

### Intermediate region

Between approximately 0.40 and 0.60, the number of detections varies much more gradually:

| Threshold | Detections |
| ---: | ---: |
| 0.40 | 573 |
| 0.50 | 502 |
| 0.56 | 481 |
| 0.60 | 452 |

This region is considerably more stable than the low-threshold region.

The reference threshold used in our implementation, 0.56, lies inside this region.

It is important to note that this is not the same "plateau" as the correlation plateau used by `WiFi Sync Short`.

The actual detection plateau corresponds to the normalized autocorrelation remaining high for consecutive samples during the STF.

The curve of the number of detections versus threshold does not need to be perfectly flat.

### High-threshold region

Above 0.60, the detector becomes increasingly restrictive.

At 0.70, 334 detections were still obtained.

At 0.75, the number fell sharply to only 72.

Finally, at 0.80, no `wifi_start` tag was generated.

This shows that the correlation values present in our recorded signal are no longer high enough for long enough to satisfy both the threshold and the Min Plateau condition.

The detector therefore starts missing frame starts and eventually stops detecting them completely.

---

## 7. Influence of the input signal

The exact number of detections is specific to our experiment.

The results depend on several factors, including:

- the recorded input signal;
- noise and channel conditions;
- the number and position of frames in the recording;
- the autocorrelation window;
- the power normalization window;
- the threshold;
- the Min Plateau condition.

Therefore, another group using a different signal may obtain different numbers of detections or may observe a flatter region for some threshold values.

The important result is not to reproduce a specific curve but to understand how the threshold changes the behavior of the detector.

---

## 8. Failure case

The threshold experiment directly provides a practical example of a case where the detection method fails.

For:

- `Threshold = 0.80`
- `Min Plateau = 2`

the detector generated:

**0 `wifi_start` tags**

For our recorded signal, the normalized correlation does not remain above 0.80 for the required number of consecutive samples.

As a result, no frame start is declared.

This demonstrates one important limitation of threshold-based detection:

**if the threshold is too high, valid frames can be missed completely.**

The value 0.80 is specific to our signal and configuration and should not be considered a universal failure threshold for IEEE 802.11a.

---

## 9. Other limitations of the approach

### Fixed number of forwarded samples

After detecting a frame, `OFDM Sync Short` forwards a fixed number of samples to the following receiver stages.

This limits the maximum frame size that can be processed by this approach.

### Closely spaced frames

Another limitation occurs when two frames arrive very close to each other.

While the samples associated with one detected frame are already being forwarded, another frame arriving shortly afterwards may not be detected.

The reference article gives the example of a CTS frame arriving shortly after an RTS frame.

A possible improvement would be to continue monitoring the autocorrelation while the current frame is being forwarded.

### Autocorrelation versus matched filtering

The initial detector uses autocorrelation because it has a relatively low computational cost.

A matched filter could detect the known STF more robustly, but it would require significantly more computation.

The article explains that matched filtering would require 16 complex multiplications for every input sample, whereas the autocorrelation approach requires only one.

Because frame detection must operate continuously on the complete incoming signal at full sampling rate, the lower computational cost is important.

Matched filtering is therefore used later in the receiver, where the amount of data to process has already been reduced.

---

## 10. Conclusion

During Week 2, the `WiFi Sync Short` block was studied as the first decision stage of the IEEE 802.11a frame detector.

The block uses the normalized autocorrelation coefficient produced during Week 1 to detect the characteristic plateau generated by the Short Training Field.

When the correlation remains above the threshold for the required number of consecutive samples, the block declares a possible frame start and generates a `wifi_start` tag.

The reference article requires three consecutive samples above the threshold. In our implementation, this corresponds to:

`Min Plateau = 2`

This parameter was therefore kept constant during the experiment.

The effect of the threshold was studied using nine values between 0.20 and 0.80 while keeping all other parameters unchanged.

The results were:

| Threshold | Number of detections |
| ---: | ---: |
| 0.20 | 3089 |
| 0.30 | 1205 |
| 0.40 | 573 |
| 0.50 | 502 |
| **0.56** | **481** |
| 0.60 | 452 |
| 0.70 | 334 |
| 0.75 | 72 |
| 0.80 | 0 |

The experiment clearly demonstrates the trade-off introduced by the threshold.

A low threshold makes the detector highly sensitive but allows many correlation events to trigger a detection.

An intermediate threshold provides more selective behavior.

A threshold that is too high can reject the actual correlation plateaus and cause frame detection to fail completely.

The test at threshold 0.80 provides a direct experimental example of such a failure.

For the following stages of the receiver, the reference configuration was restored to:

- `Threshold = 0.56`
- `Min Plateau = 2`

The next step, studied in Week 3, is the `WiFi Sync Long` block and carrier frequency offset correction.