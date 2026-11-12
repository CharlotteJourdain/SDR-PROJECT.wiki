# SDR Project – IEEE 802.11a Receiver

This wiki documents the progressive implementation and study of an **IEEE 802.11a OFDM receiver using GNU Radio**.

The project is based on the receiver architecture presented in the article *“An IEEE 802.11a/g/p OFDM Receiver for GNU Radio”*. Each week focuses on a different part of the receiver, combining theoretical understanding, GNU Radio implementation and experiments with relevant parameters.

## Project progress

- [[Week 1 - Frame Detection]]
- [[Week 2 - OFDM Sync Short]]
- [[Week 3 - OFDM Sync Long]]
- [[Week 4 - Symbol Alignment]]
- Week 5 - Phase Offset Correction
- Week 6 - OFDM Equalization and SIGNAL Field
- Week 7 - Payload Decoding
- Week 8 - Complete Receiver and Interoperability

## Current receiver

The receiver is being built progressively in GNU Radio. At the current stage, the implemented chain includes:

**Input I/Q samples → Frame Detection → WiFi Sync Short → WiFi Sync Long**

The next step is precise OFDM symbol alignment using the Long Training Field.
