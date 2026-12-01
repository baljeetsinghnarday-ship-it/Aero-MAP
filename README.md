# AeroMap

**A phone-powered aerial perception and 3D mapping platform.**

AeroMap is an experimental drone platform built around a smartphone-mounted sensing payload. The phone captures video and sensor data; computer-vision and 3D-reconstruction software process that data into information about the surrounding environment.

The project brings together four engineering areas:

1. **Smartphone perception** — Android camera capture, camera switching, GPS and motion-sensor data, and YOLO-based human/object detection.
2. **3D reconstruction** — LingBot-Map experiments that estimate scene geometry and camera motion from video.
3. **Airframe and propulsion** — custom airframe, phone mount, landing gear, motors, propellers and battery system.
4. **Custom electronics** — flight-controller, ESC and power-electronics design, PCB layout and firmware.

> **Status:** Research and development. Individual subsystems are at different stages; this repository records design work, experiments and validation as they progress. It does not claim the aircraft is flight-ready.

## System concept

```text
 Smartphone mounted on airframe
              |
              v
    Android camera + sensors
              |
      Video / timestamps
       GPS / IMU data
              |
       +------+------+
       |             |
       v             v
  YOLO detection   LingBot-Map
  people/objects   3D reconstruction
       |             |
       +------+------+
              |
              v
  Scene understanding, depth,
  camera poses and 3D outputs
```

The long-term objective is to connect the perception pipeline with a custom-designed aerial platform and a repeatable data-capture workflow.

## Subsystems

### Android sensing and perception
- Video capture from the smartphone.
- Switching between available phone cameras.
- Camera metadata and calibration.
- Timestamp alignment between camera frames and motion sensors.
- GPS and sensor-data capture.
- YOLO-based human and object detection.
- Export of captured data for offline processing.

### 3D reconstruction — LingBot-Map
The current research workflow includes frame extraction, LingBot-Map inference, camera-pose decoding, camera-to-world trajectory generation, depth-based point-cloud generation and Viser visualization.

### Camera switching and KITTI-oriented capture
AeroMap investigates switching between phone cameras to improve visual coverage and to explore KITTI-compatible data capture.

Capture records should preserve, where available:
- Camera identity and image dimensions.
- Frame timestamps and timestamp convention.
- Camera calibration/intrinsics.
- Camera-to-IMU timing information.
- GPS and other sensor metadata.

**KITTI compatibility is an engineering objective, not a claim of official KITTI compliance.** Compatibility depends on the target dataset format, calibration, synchronization and metadata requirements.

### Airframe and mechanical design
- Airframe CAD.
- Smartphone mount.
- Landing gear.
- Custom propeller CAD and exports.
- Assembly references and renders.

### Custom electronics
The supplied design screenshots show a PCB layout and schematic pages featuring an STM32H743VIT6-labelled MCU block, sensor circuitry and power-conversion sections. Exact fitted components, connectivity, revision and validation status must be confirmed against the native KiCad project.

### Propulsion and power
Documentation will cover motor specifications, custom propeller design, ESC design/interface, battery specifications and power distribution. The planned battery is a **4S LiPo**; capacity, discharge rating and electrical compatibility must be recorded from the selected parts and verified design.

## Repository layout

```text
Aero-MAP/
├── android/                 # Android camera, sensing and YOLO integration
├── ai/                      # LingBot-Map and perception experiments
├── bom/                     # Bill of materials
├── datasets/                # Capture formats and dataset documentation
├── docs/                    # Architecture, design notes and experiments
├── hardware/
│   ├── flight-controller/   # KiCad project, schematic and PCB
│   ├── esc/                 # ESC design and documentation
│   └── power-management/    # Power circuitry and distribution
├── mechanical/              # Airframe, phone mount and landing gear
├── propulsion/              # Motors, propellers and battery
└── visualization/           # Viser viewer and reconstruction tools
```

## Getting started

This repository is an engineering workspace and documentation hub. Subsystems may have separate environments and setup instructions.

1. Read this overview and the subsystem documentation.
2. Review the native flight-controller schematic and PCB files.
3. Review mechanical CAD and the smartphone mount.
4. Set up the Android camera-capture and YOLO workflow.
5. Set up LingBot-Map using its upstream installation instructions.
6. Inspect reconstruction outputs with the visualization tools.

## Hardware source files

For the KiCad flight-controller project, commit the native editable files:
- `.kicad_pro`
- `.kicad_sch`
- `.kicad_pcb`
- Custom symbol and footprint libraries, if used.
- BOM export and revision-specific ERC/DRC reports.

Screenshots are useful for the project overview and design history, but they do not replace editable source files.

## Bill of materials

The starter BOM is [bom/components.csv](bom/components.csv). Record the manufacturer, exact part number, quantity, ratings, source and status. Mark unverified values as `TBD` rather than guessing.

## Safety and validation

AeroMap is a research and engineering project. Validate hardware and software in controlled, appropriate test conditions before any operation.

- Verify electrical ratings, polarity, connectors and power distribution before applying power.
- Have mechanical assemblies and propeller integrity reviewed before powered testing.
- Document firmware, ESC and flight-controller configuration changes.
- CAD fit checks, simulation and bench tests do not establish flight readiness.
- Follow applicable local rules and appropriate supervision for drone operation.

This repository does not claim that the aircraft is flight-ready or certified.

## Development status

| Area | Status |
|---|---|
| LingBot-Map multi-video reconstruction experiments | In progress |
| Viser multi-scene visualization | In progress |
| Android YOLO integration | In progress |
| Camera switching and capture metadata | In progress |
| Flight-controller PCB | Design in progress |
| ESC electronics | To be consolidated/documented |
| Airframe and smartphone mount | CAD in progress |
| Custom propeller | Design in progress |
| 4S LiPo power system | Selection/integration to be documented |
| End-to-end integration | Planned |

Update this table as evidence changes. Prefer test logs, measurements, screenshots and revision IDs over broad claims.

## Data and repository hygiene

- Keep source CAD and source code alongside their documentation.
- Avoid committing model checkpoints, large raw videos and generated reconstruction files.
- Store large datasets and model weights externally and document how to obtain them.
- Never commit API keys, passwords, access tokens or private credentials.
- Credit upstream software, model authors, datasets and third-party references as they are integrated.

## Acknowledgements

Upstream projects, model authors, datasets and hardware references will be credited here as they are integrated and verified.

## License

No license has been selected yet. Until a license is added, all rights are reserved by the respective copyright holders; do not assume this repository grants permission to reuse its contents.
