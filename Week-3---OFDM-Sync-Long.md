# Week 3 – OFDM Sync Long and Frequency Offset Correction

## 1. Objective

The objective of Week 3 was to understand the role of the `OFDM Sync Long` block and the frequency offset correction stage of the IEEE 802.11 receiver.

Following the project guide, the main questions studied were:

- What does `OFDM Sync Long` do?
- Why is frequency offset correction necessary?
- How is the frequency offset estimated and corrected?
- Where is the correction implemented in the current receiver?
- Which parameters can be varied?
- Why does `OFDM Sync Long` have a delayed input?
- Can the delay be changed, and what is the impact?

In our GNU Radio version, the block is displayed as `WiFi Sync Long`.

---

## 2. Role of WiFi Sync Long

`WiFi Sync Short` performs the first detection of a possible IEEE 802.11 frame using the periodic Short Training Field (STF).

`WiFi Sync Long` is the next synchronization block. In the current implementation, it has two inputs:

- `in`: the direct output of `WiFi Sync Short`;
- `in_delayed`: the same signal after an external `Delay` block.

The block performs two important operations:

1. it refines the frequency offset correction;
2. it uses the Long Training Field (LTF) to locate the frame more precisely and prepare the samples for the following OFDM processing stages.

The detailed symbol-alignment algorithm is studied in Week 4. During Week 3, the focus was mainly on frequency offset correction and on understanding why the delayed input is necessary.

### Reference configuration

- `Sync Length = 320 samples`
- `Delay = 320 samples`
- `Log = Disable`
- `Debug = Disable`

This differs from the older flowgraph shown in the reference article, where a value of 240 samples appears.

In our current GNU Radio implementation, the synchronization window is 320 samples. Therefore, the 320/320 configuration was used as the reference configuration for our experiments.

---

## 3. Origin of the carrier frequency offset

A carrier frequency offset (CFO) appears when the transmitter and receiver oscillators do not operate at exactly the same frequency.

This frequency mismatch causes a progressive phase rotation in the received complex samples.

Therefore, even if two transmitted samples should ideally have the same phase, the corresponding received samples can have a phase difference.

IEEE 802.11 training sequences contain repeated patterns. The receiver can therefore measure the phase difference between two repetitions and use it to estimate the frequency offset.

---

## 4. Coarse frequency offset estimation using the STF

The Short Training Field contains a pattern that repeats every **16 samples**.

Ideally:

`s[n] ≈ s[n+16]`

With a carrier frequency offset, a phase difference appears between these two samples.

The reference article estimates the phase rotation per sample using:

**Δf_short = (1/16) arg( Σ s[n] s*[n+16] )**

The multiplication by the complex conjugate gives the phase difference between samples separated by 16 samples.

The argument is taken after summing the products, rather than averaging the individual phase values. This makes the estimation more robust to noise because samples with a small magnitude have less influence on the result.

The factor `1/16` converts the phase difference accumulated over 16 samples into a phase rotation per sample.

In the current GNU Radio implementation, this coarse estimate is performed in `WiFi Sync Short`.

---

## 5. Fine frequency offset correction in WiFi Sync Long

The current implementation also performs a finer correction using the Long Training Field.

After the coarse correction based on the STF, `WiFi Sync Long` searches for the two repeated 64-sample sequences of the LTF.

The block correlates the received samples with the known LTF and searches for two strong correlation peaks separated by approximately **64 samples**.

The remaining phase rotation can then be estimated from these two repetitions.

A simplified representation is:

**Δf_long = (1/64) arg(P1 P2*)**

where `P1` and `P2` are the complex correlation values associated with the two LTF repetitions.

Frequency synchronization is therefore performed in two stages:

| Stage | Block | Training sequence | Repetition |
| --- | --- | --- | --- |
| Coarse CFO correction | `WiFi Sync Short` | STF | 16 samples |
| Fine CFO correction | `WiFi Sync Long` | LTF | 64 samples |

The STF gives a first estimation over a short repetition period, while the longer LTF repetition is used to refine the remaining frequency error.

---

## 6. Frequency offset correction

Once a frequency offset has been estimated, the progressive phase rotation can be compensated by applying an opposite complex rotation to the received samples.

The general principle can be written as:

**s_corrected[n] = s[n] × exp(-j n Δφ)**

where `Δφ` represents the estimated phase rotation per sample.

The exact sign depends on the convention used for the frequency-offset estimate.

The purpose of this correction is to remove the progressive phase rotation introduced by the frequency difference between the transmitter and receiver.

After correction, the received OFDM symbols are better aligned in phase before the following processing stages.

---

## 7. Why is there a delayed input?

`WiFi Sync Long` must first observe a window of samples before it can determine the synchronization position.

In our implementation:

**Sync Length = 320 samples**

The direct input is used to analyse this synchronization window and locate the Long Training Field.

However, GNU Radio processes the signal as a continuous stream. Once samples have already been consumed, the block cannot simply go backwards in the input stream.

For this reason, a second copy of the signal is provided through an external `Delay` block.

The reference configuration is:

**Delay = Sync Length = 320 samples**

While the direct input is used to perform the synchronization search, the delayed branch preserves an earlier copy of the samples.

Once the synchronization position has been determined, `WiFi Sync Long` can use this delayed copy to output the appropriate samples for the following stages.

Therefore, the Delay is not simply an arbitrary latency. It is related to the synchronization window used by `WiFi Sync Long`.

---

## 8. Parameters that can be varied

### 8.1 Sync Length

`Sync Length` determines the number of samples examined by `WiFi Sync Long` during synchronization.

Our reference value is:

**Sync Length = 320 samples**

Changing this value changes the amount of signal available for the synchronization search.

### 8.2 External Delay

The external `Delay` connected to `in_delayed` can also be modified.

The reference value is:

**Delay = 320 samples**

Changing this value does not directly modify the samples used by the direct input to search for the LTF.

Instead, it changes which samples are available on the delayed branch when `WiFi Sync Long` produces its output.

An incorrect Delay can therefore shift the samples sent to the following OFDM processing stages.

### 8.3 Artificial frequency offset

Another possible experiment would be to introduce a known artificial carrier frequency offset into the input signal.

This would allow the operating range of the coarse and fine CFO estimators to be studied.

This parameter is not directly an internal parameter of `WiFi Sync Long`, but it could be modified experimentally at the input of the receiver.

### 8.4 Log and Debug

`Log` and `Debug` only control diagnostic information.

They do not modify the synchronization algorithm itself.

### 8.5 STF and LTF repetition periods

The 16-sample separation of the STF and the 64-sample separation of the LTF are defined by the IEEE 802.11 training sequences.

They are therefore not arbitrary tuning parameters.

---

## 9. Experiment 1 – Effect of Delay on synchronization tags

The first experiment used exactly the same signal portion as in Weeks 1 and 2.

### Configuration

- Input file: `Sample1_20MHz_Channel36.bin`
- Samples processed: first 2,000,000 samples
- Sample rate: 20 MHz
- `WiFi Sync Short Threshold = 0.56`
- `Min Plateau = 2`
- `Sync Length = 320`

Only the external Delay was modified.

The number of `wifi_start` tags after `WiFi Sync Short` and `WiFi Sync Long` was observed.

### Results

| Delay | Sync Short detections | Sync Long tags |
| ---: | ---: | ---: |
| 160 | 481 | 68 |
| 300 | 481 | 68 |
| 310 | 481 | 68 |
| 320 | 481 | 68 |

### Interpretation

Changing the delayed input did not change the number of Sync Short detections.

This is expected because the Delay block is located after `WiFi Sync Short`.

The number of tags observed after `WiFi Sync Long` also remained equal to **68** for the tested values.

This shows that simply counting the synchronization tags is not sufficient to observe the impact of changing the delayed branch.

The synchronization decision can remain the same even if the samples forwarded to the following receiver stages are shifted.

For this reason, a second experiment was performed further downstream in the receiver.

---

## 10. Experiment 2 – Impact of Delay on frame decoding

To observe whether an incorrect delayed input affects the samples used by the rest of the receiver, the following blocks were temporarily added after `WiFi Sync Long`:

**WiFi Sync Long → Stream to Vector (64) → FFT (64) → WiFi Frame Equalizer → WiFi Decode MAC**

These additional blocks were only used as a measurement tool during Week 3. Their detailed operation is studied in later weeks.

### 10.1 Experiment with the first 2,000,000 samples

The first decoding experiment used exactly the same 2,000,000-sample segment as the previous experiments.

For every successful run, `WiFi Sync Short` continued to produce **481 detections**.

The results obtained were:

| Delay | Detected | Valid SIGNAL | MAC decoded |
| ---: | ---: | ---: | ---: |
| 290 | 481 | 8 | 0 |
| 300 | 481 | 6 | 0 |
| 310 | 481 | 10 | 0 |
| 314 | 481 | 9 | 0 |
| 318 | 481 | 9 | 1 |
| 320 | 481 | 8 | 1 |
| 322 | 481 | 7 | 1 |
| 326 | 481 | 10 | 0 |
| 330 | 481 | 8 | 1 |
| 334 | 481 | 11 | 0 |
| 336 | 481 | 6 | 0 |
| 338 | 481 | 10 | 0 |
| 340 | 481 | 10 | 0 |
| 350 | 481 | 8 | 0 |
| 360 | 481 | 10 | 0 |

Only a very small number of frames from this portion of the recording reached successful MAC decoding.

This result demonstrates an important distinction:

**481 Sync Short detections ≠ 481 successfully decoded Wi-Fi frames**

A detection indicates that the short synchronization stage found a possible frame start.

It does not guarantee that all following synchronization, SIGNAL decoding and MAC decoding stages will succeed.

Because this 2-million-sample segment contained too few successfully decoded frames to clearly observe the influence of Delay, a supplementary experiment was performed on a longer portion of the recording.

---

### 10.2 Supplementary experiment using the complete recording

To obtain more events and make the influence of the Delay easier to observe, the experiment was repeated using the complete `Sample1_20MHz_Channel36.bin` recording.

The receiver parameters were unchanged.

The only difference was that the complete file was processed instead of limiting the experiment to the first 2,000,000 samples.

The number of Sync Short detections increased to:

**4357 detections**

This does not mean that the detector became better.

It simply means that a much longer portion of the recording was processed.

The same complete recording was used for every Delay value, so the decoded-frame counts can be compared within this experiment.

### Results

| Delay | Sync Short detections | CRC-valid decoded frames |
| ---: | ---: | ---: |
| 290 | 4357 | 0 |
| 310 | 4357 | 100 |
| 314 | 4357 | 76 |
| 320 | 4357 | 648 |
| 322 | 4357 | 451 |
| 330 | 4357 | 566 |
| 334 | 4357 | 574 |
| 336 | 4357 | 162 |
| 338 | 4357 | 362 |
| 340 | 4357 | 12 |
| 350 | 4357 | 0 |
| 360 | 4357 | 0 |

Some additional tested values produced runtime errors and were excluded from the analysis rather than interpreted as experimental results.

---

## 11. Analysis of the Delay experiments

The two experiments highlight two different effects.

### 11.1 Frame detection is independent of the delayed branch

Changing the Delay does not change the operation of `WiFi Sync Short`, because the Delay is located later in the receiver.

For the first 2,000,000 samples, the number of Sync Short detections remained equal to **481**.

The number of observed Sync Long tags also remained equal to **68** for several tested Delay values.

Therefore, an incorrect delayed input cannot necessarily be identified simply by counting synchronization tags.

### 11.2 The samples forwarded downstream are affected

The experiment using the complete recording shows that changing the Delay can have a strong impact on the ability of the following receiver stages to decode frames.

The reference value:

**Delay = 320 samples**

produced **648 CRC-valid decoded frames**.

When the Delay was moved far away from the reference value, the number of successfully decoded frames strongly decreased.

For example:

- `Delay = 290` → 0 decoded frames
- `Delay = 340` → 12 decoded frames
- `Delay = 350` → 0 decoded frames
- `Delay = 360` → 0 decoded frames

Some Delay values close to 320 still allowed many frames to be decoded.

This is reasonable because OFDM uses a cyclic prefix, which provides some tolerance to timing errors.

The results are not perfectly monotonic. The exact FFT-window position, the real recorded channel, synchronization decisions and the following equalization stages can all influence the final decoding result.

Therefore, the objective of this experiment is not to determine an exact mathematical relationship between Delay and the number of decoded frames.

### Main observation

**Changing the delayed input changes the samples delivered to the following OFDM stages.**

A sufficiently incorrect Delay can therefore prevent frames from being decoded even if the synchronization stage still produces `wifi_start` tags.

---

## 12. Difference between the reference article and the current implementation

The receiver described in the original reference article and the current GNU Radio implementation are not completely identical.

The article explains the main synchronization principles, while the current `gr-ieee802-11` implementation has evolved.

In the current implementation used in this project:

- `WiFi Sync Short` performs coarse frequency-offset estimation using the STF;
- `WiFi Sync Long` searches for the Long Training Field;
- `WiFi Sync Long` refines the remaining frequency-offset estimate using the LTF;
- the current synchronization window is 320 samples;
- the external delayed branch is configured with a Delay of 320 samples.

For the rest of the project, the current implementation is therefore used as the reference configuration.

---

## 13. Relation with Week 4

`WiFi Sync Long` is also responsible for precise OFDM symbol alignment.

This part is studied in Week 4.

The Long Training Field is correlated with a known reference sequence in order to determine the precise position of the OFDM symbols.

Week 4 will therefore study:

- how symbol alignment is performed;
- why matched filtering is used for symbol alignment;
- the implementation of Equation 6;
- why 64 samples are added in Equation 7;
- the role of the `Stream to Vector` block.

---

## 14. Conclusion

During Week 3, the role of `WiFi Sync Long` and the carrier frequency offset correction mechanism were studied.

Carrier frequency offset originates from a difference between the transmitter and receiver oscillators and produces a progressive phase rotation in the received complex samples.

The current receiver performs frequency synchronization in two stages:

1. a coarse estimate based on the 16-sample periodicity of the STF in `WiFi Sync Short`;
2. a finer residual estimate based on the repeated LTF in `WiFi Sync Long`.

The purpose of the delayed input was also investigated.

`WiFi Sync Long` must analyse a synchronization window before knowing the correct position of the frame. Since a GNU Radio streaming block cannot simply go backwards in the input stream, a delayed copy of the signal is provided.

The reference configuration used in our implementation is:

- `Sync Length = 320 samples`
- `Delay = 320 samples`

Experiments showed that changing the Delay does not necessarily change the number of synchronization tags.

With the first 2,000,000 samples, **481 Sync Short detections** and **68 Sync Long tags** were observed for several Delay values.

However, the experiment performed further downstream showed that the Delay affects the samples supplied to the following OFDM processing stages.

On the complete recording, the reference value `Delay = 320` produced **648 CRC-valid decoded frames**, while larger timing errors such as 290, 350 or 360 samples resulted in no successfully decoded frames.

The delayed input is therefore important not mainly for detecting the frame, but for ensuring that correctly positioned samples are forwarded to the following OFDM processing stages.

The next step is to study the precise symbol-alignment algorithm using the Long Training Field in Week 4.

---

## References

[1] B. Bloessl, M. Segata, C. Sommer and F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio," SRIF 2013.

[2] A. Aguiar, "Guide to Work through the 802.11a Receiver Article," Digital Communications – SDR Project.

[3] `gr-ieee802-11`, current GNU Radio implementation, in particular `sync_short.cc` and `sync_long.cc`.