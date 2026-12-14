# Validation report

## CAD checks recorded during the design session

| Check | Recorded result |
|---|---|
| Schematic ERC | 0 violations after correction |
| PCB DRC violations | 0 |
| Unconnected PCB items | 0 |
| Schematic parity | 1 warning concerning J1 footprint-filter compatibility |
| Ignored DRC checks | 2: track endpoint not centred on via; tuning-profile track geometries |

The J1 footprint warning is not silently treated as resolved. The generic schematic connector symbol's footprint filter does not match the selected MaiXu terminal-block footprint. Verify the actual connector part, mechanical dimensions and pin numbering.

## Physical validation

Not performed. No fabricated PCB, power-on test, current measurement, visual assembly inspection or measured performance data are included in this release.
