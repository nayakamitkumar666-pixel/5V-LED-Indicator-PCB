# 5V LED Indicator PCB

A compact 5V LED indicator circuit designed in **KiCad 10.0.8**. This repository records a complete introductory PCB workflow, from schematic capture through PCB layout, rule checking and manufacturing-file generation.

> **Project status:** CAD design and initial manufacturing-file generation are complete. The board has **not** been physically fabricated or electrically tested. Treat this as a learning prototype, not a production-qualified design.

## Project overview

The circuit is intended to illuminate a through-hole LED when a nominal 5V DC input is applied.

```text
J1 (+5V) -> R1 (1 kΩ) -> D1 (LED anode)
D1 (LED cathode) -> J1 (GND)
```

| Reference | Component | Schematic value | Quantity |
|---|---|---:|---:|
| J1 | 2-pin power terminal block | 5V_INPUT | 1 |
| R1 | Through-hole resistor | 1k | 1 |
| D1 | Through-hole LED | LED | 1 |

The exported component list is in [`bom/01_5V_LED_Indicator_BOM.csv`](bom/01_5V_LED_Indicator_BOM.csv).

## Repository contents

```text
5V-LED-Indicator-PCB/
├── README.md
├── LICENSE
├── .gitignore
├── hardware/
│   ├── 01_5V_LED_Indicator.kicad_pro
│   ├── 01_5V_LED_Indicator.kicad_sch
│   └── 01_5V_LED_Indicator.kicad_pcb
├── bom/
│   └── 01_5V_LED_Indicator_BOM.csv
├── manufacturing/
│   └── Gerber_Final/
│       ├── F_Cu / B_Cu
│       ├── F_Mask / B_Mask
│       ├── F_Silkscreen
│       ├── Edge_Cuts
│       ├── PTH / NPTH drill files
│       └── Gerber job file
└── docs/
    ├── design-overview.md
    ├── validation-report.md
    ├── manufacturing-notes.md
    └── images/
```

## Design information

- **EDA:** KiCad 10.0.8
- **Nominal input:** 5V DC
- **Board outline:** 48 mm × 16.5 mm, measured from the supplied Edge.Cuts Gerber coordinates
- **Components:** through-hole
- **Copper routing:** routed tracks are present on F.Cu; the project is configured with front and back copper layers
- **Manufacturing output:** six Gerber layer files, two Excellon drill files and one Gerber job file

### Footprints assigned

| Reference | KiCad footprint |
|---|---|
| D1 | `LED_THT:LED_D5.0mm` |
| J1 | `TerminalBlock:TerminalBlock_MaiXu_MX126-5.0-02P_1x02_P5.00mm` |
| R1 | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` |

These are CAD footprints, not manufacturer part numbers or proof of physical fit. Confirm the selected component datasheets, pad dimensions, lead diameters, pin numbering and polarity before fabrication or assembly.

## Circuit calculation (illustrative)

For a nominal 5V supply, an assumed LED forward voltage of 2.1V and a 1kΩ series resistor:
Estimated LED current:

I = (5.0 V - 2.1 V) / 1000 ohms
  = 0.0029 A
  = 2.9 mA

This is an illustrative estimate only. Actual forward voltage and current depend on the chosen LED, its operating point and supply tolerance. Select the final resistor and LED from verified datasheets and confirm the desired brightness.

## Workflow completed

1. Schematic capture for the 5V input, series resistor and LED.
2. Footprint assignment for J1, R1 and D1.
3. PCB placement and Edge.Cuts board outline.
4. Copper routing.
5. Schematic ERC and PCB DRC checks.
6. 3D inspection in KiCad.
7. Front silkscreen labelling.
8. Gerber and Excellon file generation.
9. Gerber Viewer inspection of the six Gerber layers and two drill files.
10. BOM export.

## Validation status

The design-session screenshots recorded these results:

| Check | Recorded result |
|---|---|
| Schematic ERC | 0 violations after correction |
| PCB DRC | 0 violations |
| Unconnected PCB items | 0 |
| Schematic parity | 1 warning related to J1 footprint-filter compatibility |
| Ignored DRC tests | 2: track endpoint not centred on via; tuning-profile track geometries |

The J1 warning should be reviewed: the generic schematic connector's footprint filter does not match the selected MaiXu terminal-block footprint. Confirm the actual connector and its pin-to-net mapping. A zero-violation DRC is not proof of electrical correctness, component compatibility, fabrication yield or safety.

No physical PCB build, power-on test, LED current measurement or manufacturing inspection has been performed yet.

## Manufacturing outputs

The [`manufacturing/Gerber_Final/`](manufacturing/Gerber_Final/) directory contains:

- `01_5V_LED_Indicator-F_Cu.gbr`
- `01_5V_LED_Indicator-B_Cu.gbr`
- `01_5V_LED_Indicator-F_Mask.gbr`
- `01_5V_LED_Indicator-B_Mask.gbr`
- `01_5V_LED_Indicator-F_Silkscreen.gbr`
- `01_5V_LED_Indicator-Edge_Cuts.gbr`
- `01_5V_LED_Indicator-PTH.drl`
- `01_5V_LED_Indicator-NPTH.drl`
- `01_5V_LED_Indicator-job.gbrjob`

The Gerber and drill files were loaded together in KiCad Gerber Viewer for visual inspection. Before ordering boards, re-plot from the final saved PCB and complete the board house's DFM review, including outline closure, drill classification, clearances, annular rings, solder-mask openings and silkscreen spacing.

## Open the design

1. Install KiCad 10.0.8 or a compatible later release.
2. Clone or download this repository.
3. Open `hardware/01_5V_LED_Indicator.kicad_pro` in KiCad.
4. Open the schematic and PCB from the project manager.
5. Open the Gerber outputs in KiCad Gerber Viewer.

## Future improvements

- Identify exact manufacturer part numbers and datasheets for D1, J1 and R1.
- Resolve or document the J1 symbol/footprint-filter warning.
- Verify physical package dimensions, polarity and connector pin mapping.
- Review track widths, clearances, annular rings and fabrication tolerances against the chosen board house rules.
- Fabricate the PCB and document measured electrical results.

## Licence

The hardware design source in this repository is licensed under **CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0)**. See [`LICENSE`](LICENSE). The licence text is included verbatim. This project is not endorsed by CERN.
---

## Project Gallery

### Circuit Schematic
![5V LED Indicator Schematic](docs/images/schematic.png)

### PCB Layout
![PCB Layout](docs/images/pcb-layout.png)

### 3D PCB Rendering
![3D PCB View](docs/images/pcb-3d-view.png)

### Gerber Manufacturing View
![Gerber Verification](docs/images/gerber-view.png)