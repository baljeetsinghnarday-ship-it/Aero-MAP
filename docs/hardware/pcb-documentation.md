# Flight-controller PCB documentation

## Initial visual references
The initial screenshots supplied for the project show:
- A routed PCB layout.
- A detailed PCB placement/routing view.
- A schematic page with an STM32H743VIT6-labelled MCU.
- A schematic page containing sensor and power-conversion sections, including a block visually labelled BMP280.

These are visual references only. Confirm all component identities and connections against the native KiCad project before treating them as authoritative.

## Files to add
- KiCad project (`.kicad_pro`)
- Schematic (`.kicad_sch`)
- PCB (`.kicad_pcb`)
- Custom symbol/footprint libraries
- BOM export
- Design-rule-check report
- Board revision and fabrication notes

## Revision record
| Revision | Date | Changes | Verification |
|---|---|---|---|
| Initial documentation | 2026-12-01 | Added from supplied screenshots | Native project files pending |

## Validation checklist
- [ ] Confirm exact MCU and sensor part numbers.
- [ ] Check schematic ERC.
- [ ] Check PCB DRC.
- [ ] Verify power rails and current requirements.
- [ ] Verify connector pinouts and programming/debug access.
- [ ] Review fabrication outputs before ordering.
- [ ] Record bench-test results against a specific board revision.
