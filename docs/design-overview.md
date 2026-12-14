# Design overview

## Objective

Create a small through-hole PCB that provides a visible indication when a nominal 5V DC input is present.

## Intended operation

The PCB file assigns J1 pin 2 to `+5V` and J1 pin 1 to `GND`. R1 is 1kΩ. The PCB data assigns R1 pad 1 to `+5V`, R1 pad 2 to `Net-(D1-A)`, D1 pad 2 (anode) to `Net-(D1-A)`, and D1 pad 1 (cathode) to `GND`. This implements the intended path: +5V → resistor → LED anode → LED cathode → GND.

Confirm this mapping against the actual connector orientation and selected component datasheets before assembly.

## Board data

- EDA file generation: KiCad 10.0.8
- Board outline: 48 mm × 16.5 mm (from Edge.Cuts Gerber coordinates)
- Through-hole components: three footprints (J1, R1, D1)
- Copper routing present on F.Cu; both F.Cu and B.Cu manufacturing plots are supplied.

## Footprints

See the footprint table in the top-level README and the exact component list in `../bom/01_5V_LED_Indicator_BOM.csv`. Manufacturer part numbers have not yet been specified.
