# VLSI Biomedical Analog Front End

**Enhanced Integrating-Sampler Circuit for Wide-Offset, High-Impedance Biopotential Sensing**

Analog IC design and schematic-level simulation of a low-power biopotential signal-conditioning front end using Cadence Virtuoso and a generic 180 nm CMOS PDK.

![Status](https://img.shields.io/badge/Status-Phase%20I%20completed-blue)
![Technology](https://img.shields.io/badge/CMOS-180%20nm-informational)
![EDA](https://img.shields.io/badge/EDA-Cadence%20Virtuoso-informational)

## Overview

Wearable biopotential acquisition requires conditioning very small signals while limiting electrode loading, low-frequency noise and the effect of electrode DC offsets. This academic team project investigates integrating-sampler architectures for such applications, beginning with reconstruction and simulation of the published reference design.

## Objectives

- Combine signal amplification, filtering and sampling in an integrating-sampler architecture.
- Use chopper stabilization to address low-frequency circuit noise.
- Develop and validate low-power analog building blocks and clock generation.
- Investigate improved electrode-offset tolerance and input impedance.
- Evaluate system-level gain, bandwidth, noise, power and stability following integration.

## Functional architecture

```mermaid
flowchart LR
    A[Biopotential input] --> B[Chopper input stage]
    B --> C["Integrating sampler: gm-OTA-C"]
    C --> D[Conditioned samples]
    D -.-> E[ADC interface: reference architecture]
    F[Clock and voltage booster] -.-> B
    F -.-> C
```

Conceptual signal flow only; not a complete transistor-level implementation. The reference architecture includes a DC servo loop and SAR ADC. Complete system integration is pending.

## Phase I progress

| Circuit block | Status |
| --- | --- |
| [Chopper](circuits/chopper/README.md) | Functionally verified in transient simulation |
| [Integrating sampler](circuits/integrating-sampler/README.md) | Standalone operation verified |
| [Voltage / clock booster](circuits/clock-booster/README.md) | Functionally verified in transient simulation |
| [OTA](circuits/ota/README.md) | Optimized and simulated; bias refinement remains |
| [gm cell](circuits/gm-cell/README.md) | Designed and simulated; current mismatch requires tuning |
| Input-impedance enhancement | In progress |
| Offset cancellation | In progress |
| Complete AFE | Integration pending |

## Tools and methods

Cadence Virtuoso schematic editor, Analog Design Environment, waveform analysis, transient simulation and DC operating-point analysis. Planned next steps include gm/ID-based sizing, end-to-end simulation, PVT analysis and layout verification (DRC/LVS).

## Repository guide

- [Architecture and scope](docs/architecture.md)
- [Simulation methodology](simulations/README.md)
- [Phase I results and reference benchmarks](results/README.md)
- [Development roadmap](docs/roadmap.md)
- [References](docs/references.md)

## Academic context

Project I (22EC590), Department of Electronics and Communication Engineering, Thiagarajar College of Engineering, November 2026. This is a collaborative academic project and an ongoing simulation study, not a fabricated IC or a clinically validated medical device.

## Reference

J. Zheng, W.-H. Ki and C.-Y. Tsui, “A Fully Integrated Analog Front End for Biopotential Signal Sensing,” IEEE TCAS-I, 2018. [DOI: 10.1109/TCSI.2018.2854741](https://doi.org/10.1109/TCSI.2018.2854741).

Detailed unpublished enhancement designs, raw project documents and proprietary PDK assets are not distributed in this public portfolio repository.
