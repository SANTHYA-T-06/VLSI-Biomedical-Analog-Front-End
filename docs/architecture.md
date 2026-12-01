# Architecture and scope

The reference AFE integrates gain, anti-alias filtering and sampling using a gm-OTA-C structure. Chopping addresses low-frequency amplifier noise; clock boosting supports switch operation. The published design also uses coarse and fine DC servo loops to reject electrode offset and a 12-bit SAR ADC for digitization.

This project reconstructs key blocks in Cadence Virtuoso before investigating improved electrode-offset tolerance and input impedance. The enhancement blocks are not yet fully validated. This public summary does not disclose the unpublished enhancement implementation or claim novelty has been independently established.

## Design considerations

- Input loading and electrode DC offset
- Thermal and flicker noise
- Transconductance, bias current and voltage headroom
- Sampling and clock timing
- Power, linearity and stability

The ADC is part of the reference architecture; no completed ADC implementation is claimed for Phase I.
