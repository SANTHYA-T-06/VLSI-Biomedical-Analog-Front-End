# Results and benchmarking

## Phase I block-level simulation

| Block | Reported outcome |
| --- | --- |
| Chopper | Correct polarity switching, approximately 20 kHz |
| Clock booster | Approximately 1.70 V boosted from 1.2 V |
| Integrating sampler | Expected integration and sampling behavior reported |
| OTA | Most DC branch currents within approximately 2% of expected values; some deviations remain |
| gm cell | Output-current mismatch; optimization pending |

These summaries are from the November 2026 Project I report (Chapter 4 and Chapter 6). They are simulation results, not independent measurements or new simulations performed for this repository.

## Published baseline versus project status

| Metric | Zheng et al. (2018), published chip | Integrated project AFE |
| --- | --- | --- |
| CMOS process | 180 nm | 180 nm simulation environment |
| Supply | 1.2 V | Nominal 1.2 V reference |
| In-band gain | 58 dB | Not yet established |
| Input-referred noise density | 46 nV/√Hz | Not yet established |
| Electrode offset tolerance | ±60 mV | Not yet established |
| Quiescent power | Approx. 9.24 µW (1.2 V × 7.7 µA) | Not yet established |
| ADC sample rate | 5 kS/s | No completed ADC claimed |

Published baseline values are not project achievements. Compare future results only with consistent measurement conditions and circuit boundaries.

Reference: [Zheng et al., IEEE TCAS-I, 2018](https://doi.org/10.1109/TCSI.2018.2854741).
