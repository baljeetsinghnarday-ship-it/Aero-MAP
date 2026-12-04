# Aero-MAP Design Files

This directory documents the editable electronics and mechanical design assets for Aero-MAP. The native source files are the authoritative design records; screenshots are provided separately for visual reference.

> **File availability:** This README is an inventory and placement guide. The binary CAD, KiCad and EasyEDA files are not included in this documentation-only change. Add the source files at the paths below when uploading the design assets.

## Flight-controller electronics

Place the electronics source files under `hardware/flight-controller/`.

### KiCad project and board files

| Source file | Destination |
|---|---|
| `234.kicad_pro` | `hardware/flight-controller/kicad/234.kicad_pro` |
| `234.kicad_pcb` | `hardware/flight-controller/kicad/234.kicad_pcb` |
| `Best but old.kicad_pro` | `hardware/flight-controller/kicad/archive/Best but old.kicad_pro` |
| `Best but old.kicad_pcb` | `hardware/flight-controller/kicad/archive/Best but old.kicad_pcb` |

### Schematics

| Source file | Destination |
|---|---|
| `1.kicad_sch` | `hardware/flight-controller/kicad/schematics/1.kicad_sch` |
| `2.kicad_sch` | `hardware/flight-controller/kicad/schematics/2.kicad_sch` |
| `3.kicad_sch` | `hardware/flight-controller/kicad/schematics/3.kicad_sch` |

### Custom KiCad symbol libraries

| Source file | Destination |
|---|---|
| `1-easyedapro.kicad_sym` | `hardware/flight-controller/kicad/symbols/1-easyedapro.kicad_sym` |
| `2-easyedapro.kicad_sym` | `hardware/flight-controller/kicad/symbols/2-easyedapro.kicad_sym` |
| `3-easyedapro.kicad_sym` | `hardware/flight-controller/kicad/symbols/3-easyedapro.kicad_sym` |

### EasyEDA Pro source projects

Keep the original editable EasyEDA Pro projects under `hardware/flight-controller/easyeda/`.

- `1.epro`
- `2.epro`
- `3.epro`

## Mechanical CAD and 3D exports

Place neutral CAD exchange files under `mechanical/airframe/`.

| Source file | Destination | Notes |
|---|---|---|
| `Prototype-1.step` | `mechanical/airframe/prototype-1/Prototype-1.step` | Prototype airframe export |
| `race_x5_drone (2).step` | `mechanical/airframe/references/race_x5_drone (2).step` | Reference model; retain its source attribution and applicable license |

## Revision and source-of-truth notes

- Keep the current KiCad project, board and schematic revisions together where practical.
- Keep superseded board revisions in an archive directory; do not silently overwrite them.
- Preserve the original `.epro` files alongside any converted or exported formats.
- Keep custom symbol libraries with the project and document any required library-table configuration.
- Record the CAD source URL, author/creator attribution, units and revision for each imported or adapted mechanical model.
- Do not treat a STEP export as a substitute for the original editable CAD document.
- Before fabrication or flight testing, independently review the schematics, footprints, board rules, BOM, mechanical clearances and power-system compatibility.

## Related files

- [Airframe design notes](../../mechanical/airframe/README.md) — add or link the mechanical design notes here when that file is available on the target branch.
- [Project overview](../../README.md) — Aero-MAP scope, architecture and development status.
