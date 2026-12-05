# SDR Project – IEEE 802.11a/g OFDM Receiver

This Wiki documents the progressive study, implementation and experimental validation of an **IEEE 802.11 OFDM receiver using GNU Radio**.

The project is mainly based on the receiver architecture presented by Bloessl et al. in *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio* and on the weekly project guide.

The receiver was studied progressively rather than as a single black box. Each week focuses on one part of the processing chain and combines theoretical understanding, inspection of the GNU Radio implementation and experimental validation.

The project starts with frame detection and synchronization and progressively reaches the complete decoding chain. In the final stage, the receiver was tested **over the air using an ADALM-Pluto SDR**, and real IEEE 802.11 frames were successfully decoded and inspected in Wireshark.

---

## Project Progress

The different stages of the receiver are documented in the following pages:

- [Week 1 – Frame Detection](Week-1-Frame-Detection)
- [Week 2 – OFDM Sync Short](Week-2-OFDM-Sync-Short)
- [Week 3 – OFDM Sync Long](Week-3-OFDM-Sync-Long)
- [Week 4 – Symbol Alignment](Week-4-Symbol-Alignment)
- [Week 5 – Phase Offset Correction](Week-5-Phase-Offset-Correction)
- [Week 6 – OFDM Equalization and SIGNAL Field](Week-6-OFDM-Equalization-and-SIGNAL-Field)
- [Week 7 – Payload Decoding](Week-7-Payload-Decoding)
- [Week 8 – Complete Receiver and Interoperability](Week-8-Complete-Receiver-and-Interoperability)

Each page contains the theoretical background required to understand the corresponding receiver stage, together with the GNU Radio implementation, experiments and obtained results.

---

## Receiver Progression

The project progressively follows the complete IEEE 802.11 OFDM receiver chain.

```text
Received I/Q samples
        ↓
Frame Detection
        ↓
WiFi Sync Short
        ↓
WiFi Sync Long
        ↓
OFDM Symbol Alignment
        ↓
64-point FFT
        ↓
Phase Correction
        ↓
Channel Equalization
        ↓
SIGNAL Information
        ↓
Payload Decoding
        ↓
MAC Parsing
        ↓
Wireshark
```

During the first weeks, the different blocks were studied individually using recorded signals.

This made it possible to isolate one processing stage at a time and understand how each parameter affects the receiver.

The final weeks then connected these stages into a complete receiver capable of processing real IEEE 802.11 transmissions.

---

## Main Receiver Configuration

The reference configuration used throughout most of the project is summarized below.

| Parameter | Value |
|---|---:|
| Sample rate | 20 MS/s |
| FFT size | 64 |
| Short-training periodicity | 16 samples |
| Correlation window | 48 samples |
| Sync Short threshold | 0.56 |
| Minimum plateau | 2 |
| Sync Long length | 320 samples |

These parameters were not only used as fixed values.

Several of them were varied experimentally in order to understand their influence on detection and decoding performance.

---

## Experimental Approach

Different types of experiments were used depending on the receiver stage being studied.

### Recorded I/Q Signals

Recorded baseband signals were used during most of the first stages of the project.

Using recordings has an important advantage: exactly the same samples can be processed several times while changing only one parameter.

This was particularly useful for studying:

- frame detection;
- synchronization;
- symbol alignment;
- phase correction;
- channel equalization;
- payload decoding.

For some parameter studies, only a limited number of samples was processed in order to reduce execution time while keeping the same input segment for every configuration.

For other experiments, a larger part or the complete recording was used.

The exact configuration is indicated on the corresponding weekly page.

---

### GNU Radio Experiments

GNU Radio Companion was used to progressively build and study the receiver.

Intermediate signals and tags were observed at different positions in the flowgraph in order to understand the behaviour of the individual blocks.

The GNU Radio experiments included, among others:

- observation of frame-detection tags;
- variation of the Sync Short threshold;
- variation of the Sync Long delay;
- observation of synchronized OFDM symbols;
- constellation visualization;
- phase-correction experiments;
- channel equalization;
- MAC decoding.

This progressive approach made it possible to connect the theoretical operations described in the reference paper with their implementation in the GNU Radio receiver.

---

### Offline Python Analysis

Python was used when additional analysis of intermediate receiver signals was useful.

These scripts complemented the GNU Radio experiments and allowed some processing stages to be inspected more directly.

Examples include:

- matched-filter analysis of the Long Training Field;
- FFT-domain analysis;
- constellation visualization;
- comparison before and after pilot-based phase correction;
- channel estimation and equalization;
- EVM calculation;
- deinterleaving experiments;
- scrambling and descrambling experiments;
- analysis of recorded Wi-Fi bursts;
- processing and plotting parameter-study results.

These analyses were used to better understand the internal behaviour of the receiver and to provide quantitative results in addition to the GNU Radio observations.

---

## Final Over-the-Air Receiver

The final stage of the project replaced the prerecorded File Source with an **ADALM-Pluto SDR**.

This allowed the complete receiver to operate directly on signals acquired from the RF environment.

The main OTA configuration was:

```text
Center frequency : 5.18 GHz
Sample rate      : 20 MS/s
RF bandwidth     : 20 MHz
RX gain          : 40 dB
Threshold        : 0.56
Window size      : 48 samples
Minimum plateau  : 2
```

The complete OTA processing chain was:

```text
ADALM-Pluto
      ↓
Frame Detection
      ↓
WiFi Sync Short
      ↓
WiFi Sync Long
      ↓
Stream to Vector
      ↓
64-point FFT
      ↓
WiFi Frame Equalizer
      ↓
WiFi Decode MAC
      ↓
WiFi Parse MAC
      ↓
Wireshark Connector
```

Real IEEE 802.11 frames were successfully decoded at **5.18 GHz**.

One clear example was a real Beacon frame containing:

```text
Subtype: Beacon
SSID: Vodafone-AC73F7
```

The recovered SSID demonstrates that the received signal successfully passed through the complete processing chain up to MAC parsing.

Decoded frames were also exported to a PCAP file and inspected in Wireshark.

Several IEEE 802.11 frame types were observed, including:

- Beacon;
- ACK;
- RTS;
- Block ACK.

The complete OTA experiment and its results are presented in detail in **Week 8**.

---

## Parameter Studies

Several important receiver parameters were investigated experimentally during the project.

### Sync Short Threshold

The influence of the frame-detection threshold was studied during Week 2.

The tested values ranged from **0.20 to 0.80**.

The experiment showed that increasing the threshold progressively reduces the number of detected frame starts.

A very high threshold can become too restrictive: at a threshold of **0.80**, no frame start was detected in the tested signal segment.

The reference value retained for the following experiments was:

```text
threshold = 0.56
```

The complete results are presented in Week 2.

---

### Synchronization Delay

The delay used around the Long Training Sequence synchronization stage was investigated during Week 3.

Changing this delay did not modify the number of frame starts detected by `WiFi Sync Short`, because the modification was located later in the receiver chain.

However, it strongly affected the number of frames that could be successfully decoded.

This experiment demonstrated the importance of correct alignment for the following FFT and decoding stages.

The reference configuration used:

```text
sync_length = 320 samples
```

The complete experiment is presented in Week 3.

---

### Correlation Window

The correlation window was studied as part of the frame-detection process and was later tested again using the complete OTA receiver.

During the OTA validation, the following values were tested:

```text
16, 32, 48, 64 and 80 samples
```

All configurations were measured for 30 seconds with the same main receiver parameters.

The number of decoded Beacons from the selected access point was:

| Window size | Vodafone Beacons / 30 s |
|---:|---:|
| 16 | 0 |
| 32 | 44 |
| 48 | **52** |
| 64 | 36 |
| 80 | 48 |

Among the tested values, **48 samples produced the highest Beacon count under our experimental conditions**.

This OTA experiment complements the earlier study of the correlation window by showing its influence on the complete decoding chain.

---

### PlutoSDR RX Gain

The physical RF receive gain was also varied during the final OTA experiment.

The tested values were:

```text
0, 10, 20, 30, 40, 50 and 60 dB
```

Each acquisition lasted 30 seconds.

| RX Gain | Vodafone Beacons / 30 s |
|---:|---:|
| 0 dB | 0 |
| 10 dB | 2 |
| 20 dB | 41 |
| 30 dB | 47 |
| 40 dB | **48** |
| 50 dB | 41 |
| 60 dB | 37 |

The best measured region was approximately **30–40 dB**.

The highest measured Beacon count was obtained at **40 dB**, with 48 Beacons in 30 seconds.

The experiment also showed that simply increasing the RF gain does not continuously improve decoding performance.

The complete results and interpretation are presented in Week 8.

---

## Main Results

The following table summarizes some of the main experimental results obtained throughout the project.

| Stage | Main result |
|---|---|
| Frame detection | Influence of the correlation window investigated |
| Sync Short | Threshold sweep from 0.20 to 0.80 |
| Sync Long | Influence of synchronization delay demonstrated |
| Symbol alignment | Two main LTF correlation peaks separated by 64 samples |
| Phase correction | EVM reduced from 0.136 to 0.115 |
| Channel equalization | EVM reduced from 0.9033 to 0.1949 |
| Deinterleaving | BPSK and QPSK mappings reproduced |
| Descrambling | Original sequence recovered with 0 bit errors in the controlled experiment |
| Recorded Wi-Fi decoding | Real Beacon frames and SSIDs recovered |
| OTA reception | Real IEEE 802.11 frames decoded at 5.18 GHz |
| Wireshark | Decoded MAC frames successfully inspected |
| RX gain experiment | Best measured region around 30–40 dB |
| OTA window experiment | Highest selected-AP Beacon count at window size 48 |

The complete methodology, figures and interpretation associated with each result are provided on the corresponding weekly pages.

---


## Use of Artificial Intelligence

Artificial Intelligence was used as a **support tool** during this project. The main tool used was **ChatGPT by OpenAI**.

Its use was mainly limited to:

- **brainstorming and discussion**, for example to clarify some concepts or explore possible approaches when we were unsure how to proceed;
- **coding assistance**, especially for small Python scripts, debugging and occasional help with GNU Radio or terminal commands;
- **writing assistance**, to improve the English, clarity, structure and formatting of the Wiki.

AI was used as an assistant throughout the project, while the implementation, experiments and experimental results presented in this Wiki come from our own work with GNU Radio, the provided recordings and the ADALM-Pluto SDR.

AI suggestions were reviewed and adapted before being included in the project.

This declaration is included to make our use of AI explicit and transparent.

## References

1. B. Bloessl, M. Segata, C. Sommer and F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, SRIF 2013.
2. Ana Aguiar, *Digital Communications – SDR Project – Guide to Work through the 802.11a Receiver Article*.
3. IEEE 802.11 standard – OFDM physical layer.
4. `gr-ieee802-11` GNU Radio receiver implementation.