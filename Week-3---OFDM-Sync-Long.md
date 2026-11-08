# Week 3 – OFDM Sync Long and Frequency Offset Correction

## 1. Objective

The objective of Week 3 was to understand the role of the `OFDM Sync Long` block described in Section 2.3 of the reference article.

The main points studied during this week were:

- the origin of the carrier frequency offset;
- the frequency offset estimation algorithm;
- the frequency offset correction;
- the role of the `OFDM Sync Long` block;
- the parameters that can be varied;
- the purpose of the delayed input;
- the impact of changing the delay.

In the GNU Radio version used for this project, the corresponding block is displayed as `WiFi Sync Long`.

---

## 2. Origin of the frequency offset

A carrier frequency offset can appear when the local oscillator of the transmitter and the local oscillator of the receiver do not operate at exactly the same frequency.

This frequency mismatch introduces a progressive phase rotation in the received complex samples.

The receiver therefore needs to estimate this offset and compensate for it before the OFDM symbols can be correctly processed.

---

## 3. Frequency offset estimation

The frequency offset estimation uses the periodic structure of the Short Training Field (STF).

The STF contains a pattern that repeats every **16 samples**. Ideally, during this sequence, a sample $s[n]$ should correspond to the sample $s[n+16]$.

In the presence of a frequency offset, a phase difference appears between these samples.

The reference article estimates the phase rotation per sample using:

$$
\Delta f =
\frac{1}{16}
\arg
\left(
\sum_n s[n]s^*[n+16]
\right)
$$

The multiplication by the complex conjugate gives the phase difference between samples separated by 16 samples.

The argument of the sum is used instead of averaging the individual phase values. This makes the estimation more robust to noise because samples with a larger magnitude have more influence on the result.

The factor $1/16$ converts the phase difference measured over 16 samples into a phase rotation per sample.

---

## 4. Frequency offset correction

Once the frequency offset has been estimated, the phase rotation can be compensated by applying a complex rotation to the received samples.

The correction described in the article is of the form:

$$
s[n] \leftarrow s[n]e^{i(n\Delta f)}
$$

The purpose of this operation is to compensate for the progressive phase rotation caused by the frequency difference between the transmitter and receiver oscillators.

According to Section 2.3 of the reference article, frequency offset correction is part of the synchronization stage associated with `OFDM Sync Long`.

---

## 5. GNU Radio implementation

The Week 2 receiver was extended by adding the `WiFi Sync Long` block.

The output of `WiFi Sync Short` is connected to `WiFi Sync Long` through two paths:

1. a direct path connected to the `in` input;
2. a delayed path connected to the `in_delayed` input.

The reference configuration used in the project is:

- `Delay = 240 samples`
- `Sync Length = 240`
- `Log = Disable`
- `Debug = Disable`

The value of **240 samples** for the delayed branch corresponds to the architecture shown in Figure 1 of the reference article.

The output of `WiFi Sync Long` was connected to a Tag Debug block in order to observe the tags produced by the synchronization stage.

In our installed version, `wifi_start` tags were observed at the output of `WiFi Sync Long`.

---

## 6. Parameters that can be varied

In the installed version of `WiFi Sync Long`, the main signal-processing parameter exposed in GNU Radio Companion is:

### Sync Length

The default value in our installed version is:

**Sync Length = 240 samples**

This parameter can be modified in the block configuration.

### Delayed input

The delay is not an internal parameter of `WiFi Sync Long`. It is configured using the external `Delay` block connected to `in_delayed`.

The reference value used in the receiver is:

**Delay = 240 samples**

This value can also be modified experimentally.

### Log and Debug

The `Log` and `Debug` parameters can be enabled or disabled, but they control diagnostic information rather than the synchronization algorithm itself.

### 16-sample separation

The 16-sample separation used for the frequency offset estimation is determined by the periodicity of the IEEE 802.11a Short Training Field.

It is therefore not treated as an arbitrary tuning parameter in our implementation.

---

## 7. Delayed input experiment

The project guide specifically asks whether the delayed input can be changed and what impact this modification has.

To investigate this experimentally, the same input file and receiver configuration were used while changing only the value of the external `Delay` block.

`Sync Length` was kept constant at **240 samples**.

Three delay values were tested:

- 240 samples
- 200 samples
- 160 samples

For each experiment, the number of `wifi_start` tags observed at the output of `WiFi Sync Long` was counted.

---

## 8. Results

The following results were obtained:

| Delay | Sync Length | `wifi_start` tags observed |
| ---: | ---: | ---: |
| 240 | 240 | 574 |
| 200 | 240 | 501 |
| 160 | 240 | 427 |

The reference configuration with a delay of 240 samples produced **574 observed tags**.

Reducing the delay to 200 samples reduced the number of observed tags to **501**.

With a delay of 160 samples, **427 tags** were observed.

---

## 9. Analysis of results

The experiment shows that changing the delayed input affects the behavior of the `WiFi Sync Long` stage.

For the tested input signal, reducing the delay from 240 to 200 and then to 160 samples was accompanied by a reduction in the number of `wifi_start` tags observed at the output.

This shows that changing the relative timing between the direct and delayed inputs modifies the behavior observed at the output of the synchronization block.

However, the number of `wifi_start` tags must be interpreted carefully.

A `wifi_start` tag observed at the output of `WiFi Sync Long` is an indication generated by the synchronization processing. It does **not** by itself prove that a complete IEEE 802.11 frame was successfully decoded.

Therefore, the experiment is used to demonstrate the **sensitivity of the synchronization stage to the delay value**, rather than as a direct measurement of the final packet decoding performance.

The numerical values 574, 501 and 427 are experimental results obtained with our input file and implementation. They are not values predicted by the reference article.

For the following stages of the receiver, the reference configuration was restored to:

- `Delay = 240 samples`
- `Sync Length = 240`

---

## 10. Relation with the next synchronization stage

`WiFi Sync Short` provides the coarse frame detection stage based on the Short Training Field.

`WiFi Sync Long` continues the synchronization process before the OFDM symbols are processed in the frequency domain.

The next step is to study **precise symbol alignment using the Long Training Field (LTF)**.

This is investigated in Week 4, where the matched-filtering approach described in Section 2.4 of the reference article is studied.

---

## 11. Conclusion

During Week 3, the `WiFi Sync Long` block was integrated into the GNU Radio receiver and the frequency offset correction principle was studied.

The carrier frequency offset is caused by a mismatch between the transmitter and receiver oscillators. The periodicity of the Short Training Field allows this offset to be estimated from the phase difference between samples separated by 16 samples.

The reference receiver uses a delayed input before the long synchronization stage. In our implementation, the reference delay is **240 samples**.

The influence of this delay was investigated experimentally. With the same input signal and `Sync Length = 240`, the number of `wifi_start` tags observed at the output changed from **574** with a delay of 240 samples, to **501** with 200 samples, and **427** with 160 samples.

This experiment confirmed that changing the delayed input affects the synchronization behavior. The reference configuration of **240 samples** was restored after the experiment.

The receiver is now ready for the next stage: precise OFDM symbol alignment using the Long Training Field.