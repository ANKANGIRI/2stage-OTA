# Two-stage CMOS OTA in TSMC 180 nm

This project explores how Miller compensation and capacitive loading affect a two-stage operational transconductance amplifier (OTA). The design uses a 1.8 V supply and targets a non-inverting closed-loop gain of 2 V/V.

The initial design exceeded the DC gain requirement but fell short of the 1 MHz gain-bandwidth target. The report also presents revised transistor sizing for a 100 pF load.

## Project files

- [Design report](OTA_Disign_Report-1.pdf) — hand calculations, transistor dimensions, simulation plots, and the 100 pF redesign.
- [LTspice schematic](closed_loop.asc) — transistor-level testbench configured for a 20 ms transient analysis.

## Circuit architecture

M1 and M2 form the NMOS differential input pair. The PMOS current mirror M3–M4 converts the differential current to a single-ended signal at `Vout1`. This node drives M5, the common-source second stage. M6 supplies the current sink, while M7 and M0 set the input pair's tail current. The series R1–C2 network connects the second-stage output back to the first stage for frequency compensation.

## Performance reported for the initial design

| Parameter | Design target | Reported simulation |
| --- | ---: | ---: |
| Open-loop DC gain | ≥ 40 dB | ≈ 60 dB |
| Phase margin | 60° | ≈ 90° |
| Gain-bandwidth product | 1 MHz | ≈ 800 Hz |
| Closed-loop voltage gain | 2 V/V nominal | 0.59 V/V at 1 kHz |

The report estimates the 1 kHz gain from a 5.9 mV peak-to-peak output swing for a 10 mV peak-to-peak input. This measurement is frequency-specific. The table summarizes the report's initial results and has not been independently reproduced with the supplied schematic.

## Run the transient simulation

1. Install LTspice and place an authorized copy of `tsmc018.lib` alongside `closed_loop.asc`. The model library is required and is absent from this repository.
2. Open `closed_loop.asc`. Check that the NMOS and PMOS model names match the definitions in your library.
3. Select **Run**. The schematic uses `.tran 20m` and a 1 kHz sine wave with a 0.9 V offset and 5 mV peak amplitude.
4. Probe `V+` and the common drain of M5 and M6. The label `Vout1` identifies the intermediate node. For easier plotting, label the common drain `Vout` in a working copy.
5. Measure both peak-to-peak voltages over the same settled cycles. Divide the output swing by the input swing to obtain the gain magnitude at 1 kHz.

## Reproducing the gain-of-two test

The supplied schematic combines the redesign's 50 pF compensation capacitor and 2 kΩ nulling resistor with several original transistor widths. Check the dimensions and bias current against Table 2 of the report before evaluating the redesign.

For a conventional non-inverting test, make these changes in a copy of the schematic.

- Connect C1 (100 pF) from the M5–M6 output node to ground. It currently sits in series with the path to R2.
- Keep the sine source on `V+`. Move the R2–R3 junction from `V+` to `V-` and disconnect the fixed 0.9 V source from that node so feedback can set its voltage.
- Connect R2 directly from the output to `V-`. Use equal resistors, for example R2 = R3 = 100 kΩ, for an ideal gain of `1 + R2/R3 = 2`. The supplied 200 kΩ and 100 kΩ values would give 3 V/V in this configuration.
- Return R3 to a 0.9 V reference to center the output near mid-supply. Run a DC operating-point check before measuring the AC swing.

The supplied transient analysis measures waveform amplitude. Verifying gain-bandwidth and phase margin requires a separate small-signal AC test that preserves the DC operating point.

## Author

Ankan Giri · Design Assignment 2 · May 2026
