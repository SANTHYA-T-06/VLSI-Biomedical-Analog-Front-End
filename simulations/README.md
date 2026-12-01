# Simulation methodology

The Phase I report describes schematic-level design in Cadence Virtuoso with a generic 180 nm CMOS process. The main analyses were transient simulation (chopper, clock booster and integrating sampler) and DC operating-point analysis (OTA and gm cell).

## Verification workflow

1. Check schematic connectivity and establish bias and clock conditions.
2. Run standalone transient or DC tests and compare behavior against the reference.
3. Document waveforms, test conditions and discrepancies.
4. Refine transistor sizing and repeat the checks before integration.
5. Evaluate integrated gain, frequency response, noise, offset range, input impedance, power and PVT variation.

Future waveform exports should specify testbench conditions, analysis type, units and circuit revision. No raw simulator files or PDK assets are included. The available documentation is not yet a runnable Cadence project.
