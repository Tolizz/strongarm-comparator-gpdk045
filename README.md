# StrongARM Dynamic Comparator: Schematic to Layout (GPDK045, 1.2 V)

A 10-transistor StrongARM latch comparator, designed, laid out and verified in **Cadence Virtuoso**.
The flow covers Spectre simulation, full-custom layout, **DRC and LVS clean with PVS**, and post-layout (extracted) simulation.

Built for the *VLSI Systems Design* course at the Aristotle University of Thessaloniki (winter 2026–27) by **Athanasios Bogiatzis** and **Apostolos Paparseniou**.

**Highlights:**

- 256 ps decision time with a 200 mV input difference (343 ps post-layout)
- About 7.4 µW at 100 MHz, roughly 74 fJ per comparison
- Correct decisions down to a 100 µV input difference
- Reliable operation up to a 200 MHz clock

![Layout](docs/img/layout.png)

## Circuit

![Schematic](docs/img/schematic.png)

The comparator works in two clock phases:

- **Precharge (CLK = 0):** the PMOS reset switches pull both outputs and the internal nodes to VDD.
- **Evaluation (CLK = 1):** the clocked tail NMOS turns on. The input pair turns the input voltage difference into a current difference. The cross-coupled latch then regenerates this to a full-swing digital decision.

The comparator draws no static current: it only uses energy when it makes a decision.

**Process:** GPDK045 2 V thick-oxide devices (`nmos2v` / `pmos2v`), L = 150 nm, VDD = 1.2 V, input common mode 0.6 V.

| Stage | Devices | Type | Multiplier | Total W |
| --- | --- | --- | --- | --- |
| Clocked tail switch | 1 | NMOS | 4 | 4 µm |
| Input differential pair | 2 | NMOS | 2 | 2 µm each |
| Latch, pull-down | 2 | NMOS | 2 | 2 µm each |
| Latch, pull-up | 2 | PMOS | 4 | 4 µm each |
| Output precharge switches | 2 | PMOS | 2 | 2 µm each |
| Equalization switch | 1 | PMOS | 1 | 1 µm |

All devices use a 1 µm unit width with L = 150 nm. Even multipliers keep the layout symmetric. The latch uses a 2:1 PMOS-to-NMOS ratio to balance rise and fall times.

## Verification setup

![Testbench](docs/img/testbench.png)

- **Clock:** 100 MHz, 0 to 1.2 V, 50 ps edges
- **Inputs:** 500 mV and 700 mV pulses that swap every two clock cycles, so both decisions are tested
- **Loads:** 2 fF on each output, standing in for the next stage
- **Analyses:** a 50 ns transient, plus a parametric sweep of the input difference `dvin` from 200 mV to 100 µV around 0.6 V

![Schematic waveforms](docs/img/waveforms_schematic.png)

## Layout and physical verification

The layout keeps the schematic's floorplan: the PMOS row sits under the VDD rail and the latch and input pair are mirrored around the centre equalization switch. The clocked tail device is at the bottom, next to the ground rail.

| DRC | LVS |
| --- | --- |
| ![DRC clean](docs/img/drc.png) | ![LVS match](docs/img/lvs_match.png) |

- **DRC:** clean (PVS)
- **LVS:** clean, with the extraction clean and the comparison matched (PVS 21.12)

## Results: schematic vs. post-layout

![Schematic vs extracted](docs/img/schematic_vs_extracted.png)

| ΔVin | td schematic (ps) | td extracted (ps) | Δ | Pavg schematic (µW) | Pavg extracted (µW) |
| --- | --- | --- | --- | --- | --- |
| 200 mV | 256 | 343.3 | +34 % | 7.41 | 10.50 |
| 100 mV | 388.5 | 525.3 | +35 % | 7.84 | 8.92 |
| 50 mV | 512.7 | 698.1 | +36 % | 8.48 | 8.27 |
| 10 mV | 702.3 | 966.4 | +38 % | 7.49 | 9.63 |
| 5 mV | 754.8 | 1038 | +38 % | 7.23 | 9.61 |
| 1 mV | 861.9 | 1158 | +34 % | 8.63 | 9.80 |
| 500 µV | 893.5 | 1199 | +34 % | 7.13 | 10.01 |
| 100 µV | 1015 | 1252 | +23 % | 7.29 | 10.04 |

As ΔVin shrinks, the delay grows roughly logarithmically, as expected from regenerative latch behaviour. At 100 µV the comparator still decides in about 1.25 ns, well inside the 5 ns evaluation phase. After layout, parasitics add about 35 % to the delay and 2–3 µW to the power.

![dvin sweep, schematic vs extracted](docs/img/dvin_sweep_sch_vs_ext.png)

## Limitations and next steps

- The design was not checked across PVT corners or with Monte Carlo mismatch analysis. Input-referred offset would be the next thing to characterize.
- The devices are sized generously for an educational design. A production design would trade width for less area and lower parasitics.
- Kickback noise onto the inputs was not measured.

## Repository layout

```
cadence/      Virtuoso cells: initial_version/ = first iteration (schematic, layout, extracted, testbench)
docs/
  comparator_report_gr.pdf   full design report (Greek)
  img/                       schematics, layout, DRC/LVS, simulation plots
```

## Tools

Cadence Virtuoso (Schematic, Layout Suite XL, ADE XL) · Spectre · PVS (DRC/LVS) · GPDK045
