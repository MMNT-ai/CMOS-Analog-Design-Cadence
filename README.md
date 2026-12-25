# CMOS Analog Design in Cadence Virtuoso

### MOS Characterization · Differential Pair · Cascode Amplifier

*An EECE electronics project designed and simulated in Cadence Virtuoso: comparing two NMOS device flavors, building a differential-pair amplifier, and pushing a cascode amplifier to 37.25 dB gain at 1.04 MHz bandwidth — then to 45 dB with an active-load idea.*

![Cadence](https://img.shields.io/badge/Cadence-Virtuoso%20%2F%20ADE%20XL-darkgreen) ![CMOS](https://img.shields.io/badge/CMOS-Analog%20Design-blue) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Tasks** · **Headline Results** · **Repository Structure** · **Report**

---

## Tasks

### Task 1 — MOS device characterization
Schematics and parameter extraction for two NMOS devices (`n_12_hsl130e` and `n_lv_hsl130e`), checking how threshold voltage, overdrive voltage, and intrinsic gain `gm·ro` trend with sizing against the long-channel equations. The low-voltage device has a lower `Vth` and needs a lower supply, but its intrinsic gain is smaller at the same bias, so the standard device wins for high-gain amplifiers.

| MOS 1 | MOS 2 |
| --- | --- |
| ![MOS 1 schematic](task1-mos-characterization/mos1_schematic.png) | ![MOS 2 schematic](task1-mos-characterization/mos2_schematic.png) |
| ![MOS 1 parameters](task1-mos-characterization/mos1_parameters.png) | ![MOS 2 parameters](task1-mos-characterization/mos2_parameters.png) |

### Task 2 — Differential pair amplifier
Hand analysis first (`Adm ≈ gm·Rd`), then sizing and biasing in simulation: `Rd = 22 kΩ`, `Vbias = 325 mV`, tail current ≈ 49.7 µA.

![Differential pair schematic](task2-differential-pair/diff_pair_schematic.png)

| Parameter | Hand analysis | Simulator |
| --- | --- | --- |
| Differential gain `Adm` | 21.8 dB | **20.5 dB** |
| Common-mode gain `Acm` | −26.74 dB | **−32.5 dB** |
| CMRR | — | **53 dB** |
| Common-mode input range | 347.65–900.8 mV | **700–829.79 mV** |

Trade-offs discussed in the report: larger `Rd` raises gain but shrinks output swing; larger `W/L` raises gain but adds parasitic capacitance and cuts bandwidth; longer tail device raises `ro` and CMRR at the cost of area.

### Task 3 — Cascode amplifier
Designed against a 1 MHz bandwidth constraint with a 1 pF load. The final saturation design (`Vbias = 0.48 V`, `W1/L1 = 39.58`, `W2/L2 = 37.5`, `L1 = L2 = 480 nm`, ≈22.1 µA) achieves:

- **Gain: 37.25 dB**
- **Bandwidth: 1.041 MHz** (theory predicted a 1.033 MHz pole)
- **GBW ≈ 76 MHz**

![Cascode schematic](task3-cascode-amplifier/cascode_schematic.png)
![37.25 dB gain and bandwidth](task3-cascode-amplifier/gain_37_25db_bandwidth.png)

A further idea — a load resistance with different DC (150 kΩ) and AC (20 kΩ) values, the active-load concept — reaches **45 dB** gain:

![45 dB with active load](task3-cascode-amplifier/gain_45db_active_load.png)

Saturation and sub-threshold sizing, biasing, and gain graphs are in [`task3-cascode-amplifier/`](task3-cascode-amplifier/).

---

## Repository Structure

```
CMOS-Analog-Design-Cadence/
├── README.md
├── LICENSE
├── task1-mos-characterization/   # Schematics + extracted parameters
├── task2-differential-pair/      # Differential pair schematic
├── task3-cascode-amplifier/      # Schematic, sizing, gain/BW results
├── cadence/                      # Virtuoso schematic databases (sch.oa)
│   ├── task1/schematic/
│   ├── task2/schematic/
│   └── task3/schematic/
└── docs/
    └── Electronics_Project_1_Report.pdf
```

The Cadence schematic databases are included as-is; opening them needs Cadence Virtuoso with the same PDK libraries. ADE XL simulation state/results databases are not included — the report and result images carry the numbers.

## Report

Full hand analysis, sizing flow, and simulation discussion: [`docs/Electronics_Project_1_Report.pdf`](docs/Electronics_Project_1_Report.pdf).

## License

MIT — see [`LICENSE`](LICENSE).

---
## Mohamed Mostafa Nasr
Electronics & Communications Engineering student working across Analog IC Design, Verilog/RTL, DSP, Embedded/IoT, and AI.
- GitHub: [github.com/MMNT-ai](https://github.com/MMNT-ai)
- LinkedIn: [linkedin.com/in/mohamed-mostafa-0b732234a](https://www.linkedin.com/in/mohamed-mostafa-0b732234a)
