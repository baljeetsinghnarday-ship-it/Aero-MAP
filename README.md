<div align="center">

# Aero-MAP

### A smartphone-powered aerial perception, 3D reconstruction & custom drone platform

**Phone as the sensing payload. AI as the perception layer. LingBot-Map as the 3D reconstruction engine. Custom hardware as the platform.**

[![Repository](https://img.shields.io/badge/Project-Aero--MAP-1f6feb?style=for-the-badge)](https://github.com/baljeetsinghnarday-ship-it/Aero-MAP)
[![Status](https://img.shields.io/badge/Status-Research%20%26%20Development-orange?style=for-the-badge)](#development-status)

</div>

---

## 1. What is Aero-MAP?

Aero-MAP is an experimental drone project that combines a **smartphone-mounted camera and sensor system**, **on-device object detection**, **video-based 3D scene reconstruction**, and a **custom-designed aerial platform**.

The central idea is to use a phone carried by the drone as a capable sensing unit. The phone captures the environment; an Android perception pipeline detects people and other objects; and video can be processed by **LingBot-Map** to estimate depth, camera motion and a 3D representation of the scene.

Alongside the software, the project includes the design of the drone itself: its airframe, phone mount, custom PCB, flight-controller electronics, ESCs, propulsion components, propellers and battery power system.

Aero-MAP is therefore not just a drone build or an AI demo. It is an attempt to bring together **mobile computer vision, 3D reconstruction, embedded electronics, PCB design, mechanical CAD and aerial robotics** in one documented engineering project.

> **Project status:** Research and development. The software, PCB, mechanical design and propulsion subsystems are evolving independently. This repository documents the work and does not represent the aircraft as flight-ready, certified or validated for flight.

## 2. Project at a glance

| Area | Role in Aero-MAP |
|---|---|
| Smartphone payload | Captures video and available camera/sensor metadata |
| Android perception | YOLO-based human and general object detection |
| 3D reconstruction | LingBot-Map estimates scene depth and camera poses from video |
| Camera experimentation | Camera switching and calibration work for improved capture and KITTI-oriented datasets |
| Visualization | Viser displays video alongside progressive 3D reconstruction |
| Airframe | Custom drone structure and smartphone mounting |
| Flight-controller PCB | Custom electronics design, MCU, sensors and supporting circuits |
| ESCs and power | Electronic speed-control and battery/power subsystem design |
| Propulsion | Motors and custom propeller design |
| Energy | 11.1V 5200mAh 3S LiPo reference pack; complete system compatibility remains to be verified |

## 3. Visual walkthrough

The following images are project progress captures. PCB screenshots are visual references, not substitutes for the editable KiCad design files. Reconstruction screenshots show experimental outputs, not a claim of dense or metrically validated mapping.

### PCB layout and electronics

These are the uploaded KiCad board captures. They show different visual layers/views of the same board revision.

| Board layout | Board top view |
|---|---|
| ![PCB layout overview](docs/media/Screenshot%202026-12-01%20190857.png) | ![PCB top view](docs/media/Screenshot%202026-12-01%20190933.png) |

| Copper and routing view | Additional board-layer view |
|---|---|
| ![PCB copper view](docs/media/Screenshot%202026-12-01%20190922.png) | ![PCB layer view](docs/media/Screenshot%202026-12-01%20190946.png) |

### Schematic captures

![Flight-controller schematic overview](docs/media/Screenshot%202026-11-27%20122932.png)

![IMU sensor schematic detail](docs/media/Screenshot%202026-11-19%20184548.png)

These screenshots are documentation snapshots only. The native KiCad project remains the source of truth for editable design data.

### LingBot-Map reconstruction and visualization

![3D point-cloud reconstruction](docs/media/Screenshot%202026-12-01%20115645.png)

![Viser progressive reconstruction viewer showing the drive scene](docs/media/Screenshot%202026-12-01%20121145.png)

![LingBot World reconstruction scene](docs/media/Screenshot%202026-12-01%20131123.png)

![LingBot World 2 reconstruction scene](docs/media/Screenshot%202026-12-01%20131145.png)

### Android perception research: UrbanOmniDetect

![UrbanOmniView input-source diagram excerpt from the perception research reference](docs/media/Screenshot%202026-11-15%20220031.png)

This is a cropped excerpt from the supplied research diagram, not a complete framework figure.

The Android detection work draws on **UrbanOmniDetect / UrbanOmniDetect-2**, a research framework presented in the supplied project reference as *“Calibration-Free View-Agnostic Monocular 3D Object Detection for Urban Scenes.”* The reference identifies the Columbia University AIDL Lab and lists the CVPR 2026 DriveX Workshop (Oral).

The Aero-MAP Android effort is a separate adaptation/porting effort intended to bring YOLO-based human and general object detection into an Android workflow using Kotlin and ONNX Runtime. The upstream research framework and the Android implementation should not be treated as identical: the Android port's supported features, model weights, input pipeline and performance need to be documented and tested independently.

**Upstream attribution and licensing:** the supplied reference displays an AGPL-3.0 license badge. Before redistributing adapted source code or model assets, preserve the upstream attribution, include the applicable license and notices, and review the upstream repository's exact terms. Add the canonical upstream project URL here when the source repository is finalized.

### Airframe CAD renders

| Earlier two-angle render | Later CAD render |
|---|---|
| ![Aero-MAP quadcopter concept, front and rear views](docs/media/Screenshot%202026-11-14%20163211.png) | ![Aero-MAP quadcopter CAD render](docs/media/Screenshot%202026-12-03%20113308.png) |

These images document the evolving airframe concept. They should not be interpreted as evidence of completed hardware integration or flight testing. The phone mount and camera-clearance details should be documented separately as their CAD files are added.

## 4. System architecture

The intended data flow is illustrated below. The exact division of processing between phone and host computer may evolve as the Android and reconstruction pipelines are integrated.

```text
                  AERO-MAP AIRFRAME
                         |
                Smartphone payload
                         |
             +-----------+-----------+
             |                       |
        Phone cameras           Phone sensors
             |                 GPS / IMU / time
             |                       |
             +-----------+-----------+
                         |
                 Android application
                         |
              +----------+-----------+
              |                      |
              v                      v
        YOLO inference         Video + metadata
        human detection              |
        object detection             v
                              LingBot-Map pipeline
                              depth + camera poses
                              3D reconstruction
                                      |
                                      v
                               Point-cloud output
                                      |
                                      v
                              Viser visualization
                         video + progressive 3D scene

       CUSTOM DRONE HARDWARE
       Airframe | Phone mount | Flight controller | ESCs
       Motors | Propellers | Power distribution | 3S 5200mAh LiPo
```

### The two main perception paths

**A. Android object-detection path**

The Android application is intended to use the phone camera to detect people and other objects. The project includes a YOLO-based Android port with inference work in Kotlin and ONNX Runtime. The current prototype status and supported input modes should be recorded as they are expanded; early demonstrations have included static-image inference.

**B. LingBot-Map reconstruction path**

Captured video is sampled and processed by LingBot-Map. The current experimental workflow includes frame preparation, model inference, pose decoding, camera-to-world trajectory generation, depth-based point-cloud construction and 3D visualization.

The two paths are complementary: object detection provides semantic information about what appears in the image, while reconstruction estimates the scene's geometry and camera motion. A future integration can associate detections with reconstructed frames and spatial context; that association is a development goal, not a claim that it is already complete.

## 5. 3D reconstruction — LingBot-Map

LingBot-Map is the project's video-to-3D reconstruction component. The experiments focus on recovering scene structure from a sequence of images and visualizing how the reconstruction develops as the source video advances.

The current workflow has been exercised on multiple example videos, including driving footage, LingBot World scenes, a French monument sequence and an indoor walkthrough.

### Reconstruction pipeline

1. **Video input:** load a source video and inspect its frame count, dimensions and frame rate.
2. **Frame sampling:** select frames for inference and preserve their correspondence to the source video.
3. **Model inference:** run LingBot-Map to obtain pose encodings, depth and confidence predictions.
4. **Pose decoding:** decode the pose representation into camera-to-world extrinsics and camera intrinsics.
5. **Point-cloud generation:** project valid depth pixels into 3D and transform them into the world coordinate system.
6. **Visualization:** display the source video and the accumulated 3D reconstruction in Viser.

The pose-decoding workflow uses the model's camera-to-world output directly. Coordinate conventions and calibration assumptions are important and should remain documented alongside any future changes.

### Progressive Viser viewer

The Viser viewer is designed to connect the 2D source video with its 3D reconstruction. Its intended interface includes:

- A scene selector for switching between reconstruction sequences.
- Video playback and frame navigation.
- A 3D point-cloud view that accumulates reconstructed samples.
- A relationship between the video timeline and the corresponding reconstruction samples.
- A public development view through a Cloudflare tunnel when the notebook session is running.

**Sampling limitation:** some current demonstrations use 20 reconstructed samples per video. A full-length source video can be played while the 3D reconstruction advances at those sampled positions. This is not the same as reconstructing every frame. Dense reconstruction requires additional inference over the intervening frames.

## 6. Android camera, YOLO and sensor work

The phone is intended to serve as the drone's visual sensing payload.

### Planned and ongoing capabilities

- Capture video from the phone's available cameras.
- Switch between camera modules and compare their usefulness for different scenes.
- Run YOLO-based detection for people and other objects.
- Record frame timestamps and camera metadata.
- Capture available GPS and motion-sensor data.
- Preserve calibration information and camera identity with each capture.
- Transfer or export video and metadata for reconstruction and analysis.

Camera switching is particularly relevant to the project's **KITTI-oriented data-capture experiments**. Different camera modules can have different fields of view, calibration and image characteristics, so each capture should retain the camera identity and its calibration.

### KITTI-oriented does not automatically mean KITTI-compliant

The goal is to improve dataset structure and capture quality for comparisons with driving/robotics datasets. Official compatibility requires checking the target dataset's exact file layout, calibration conventions, timestamp synchronization and sensor requirements. Aero-MAP does not claim official KITTI compliance at this stage.

## 7. Custom drone hardware

Aero-MAP includes a custom airframe and electronics effort rather than relying only on an off-the-shelf drone platform.

### Mechanical design

The initial drone design used as a starting point was publicly available on **Tinkered**: [original public CAD model](https://app.tinkered.ai/p/97362497-e260-44c6-899c-1381870e60e6?view=cad). Aero-MAP distinguishes that starting reference from subsequent project adaptations, component integration, phone-mount planning, electronics packaging and CAD iterations. The original model creator should be credited when their name is confirmed; the base airframe should not be presented as an entirely original design.

The smartphone enclosure/case is a separate CAD workstream for fitting the phone as the sensing payload.

The mechanical work includes:

- Drone frame and component layout.
- Smartphone mounting arrangement.
- Camera clearance and field-of-view considerations.
- Landing gear.
- Motor and propulsion mounting.
- Custom propeller design and associated CAD.

The phone is a significant payload, so mass, mounting stiffness, vibration, balance and camera visibility are important design constraints. CAD images and native editable files should be added as the design develops.

### Flight-controller PCB

The supplied PCB and schematic screenshots show a densely routed board and schematic pages with an **STM32H743VIT6-labelled MCU**, sensor circuitry and power-conversion sections. These screenshots are visual references; the native KiCad project is the source of truth for exact nets, parts, footprints and board revisions.

The hardware documentation should include:

- Native KiCad project, schematic and PCB files.
- MCU and sensor part numbers.
- Power-tree and regulator details.
- Connector and pinout documentation.
- Programming/debug interfaces.
- ERC and DRC reports.
- Board revision history and test results.

### ESC and power subsystem

The project also includes work on custom ESC and power electronics. The repository will keep the ESC design separate from the flight-controller design so that schematics, layouts, firmware/interfaces, component choices and validation records can be tracked independently.

### Propulsion and battery

The propulsion system includes the selected motors, custom propeller design and ESC interface. The current BOM records an **11.1V, 5200mAh 3S LiPo battery** as the reference pack. Its exact model, discharge rating, connector, dimensions and mass still need confirmation. Do not infer compatibility with the motors, ESCs or regulators from the capacity and cell count alone; the complete electrical system requires independent review.

## 8. Repository structure

```text
Aero-MAP/
├── android/                  # Android camera, sensors and YOLO application
├── ai/                       # LingBot-Map and perception experiments
├── bom/                      # Bill of materials (CSV)
├── datasets/                 # Capture formats, calibration and metadata
├── docs/
│   ├── architecture/         # System architecture and data flow
│   ├── hardware/             # PCB and electronics documentation
│   └── media/                # Project images and visual references
├── hardware/
│   ├── flight-controller/    # Flight-controller KiCad source
│   ├── esc/                  # ESC design
│   └── power-management/     # Battery input and power distribution
├── mechanical/               # Airframe, phone mount and landing gear
├── propulsion/               # Motors, propellers and battery
└── visualization/            # Viser viewer and reconstruction tools
```

## 9. Development status

| Subsystem | Current status |
|---|---|
| LingBot-Map inference experiments | Working experimental pipeline |
| Multi-video reconstruction | Five video sequences processed in the current experiment |
| Camera-pose decoding and point-cloud generation | Implemented for the current reconstruction workflow |
| Viser progressive viewer | Under active development |
| Android YOLO port | Prototype; integration and testing ongoing |
| Phone camera switching | Experimental work / calibration to be documented |
| GPS and camera/IMU metadata | Integration work to be documented |
| Flight-controller PCB | PCB and schematic design in progress |
| ESC design | To be consolidated with native source and validation |
| Airframe and phone mount | Mechanical design in progress |
| Custom propeller | Design work in progress |
| 3S 5200mAh LiPo reference pack | Listed in BOM; exact pack and complete system compatibility to be verified |
| Full end-to-end integration | Future milestone |

Statuses should be updated when a feature is demonstrated, tested or validated. A screenshot of a design is not the same as a completed hardware test.

## 10. Adding project files

To make the repository useful to other engineers, prefer original editable project files over screenshots alone.

### KiCad
Add the relevant `.kicad_pro`, `.kicad_sch`, `.kicad_pcb` files, custom libraries and a BOM export under `hardware/flight-controller/` or the matching hardware folder.

### Mechanical CAD
Add native CAD files and neutral exports (such as STEP) under `mechanical/`. Include units, revision and material assumptions.

### Android
Add the Android Studio project under `android/`, with setup instructions, tested Android/device versions and model details. Do not commit signing keys or local credentials.

### AI and reconstruction
Add scripts, configuration and reproducible instructions under `ai/` and `visualization/`. Keep large checkpoints, raw videos and generated point clouds out of ordinary Git history; link to external storage or releases when needed.

### BOM
The current consolidated list is [`docs/bom/aeromap-master-bom.csv`](docs/bom/aeromap-master-bom.csv). Open questions and unresolved conflicts are tracked in [`docs/bom/README.md`](docs/bom/README.md). The downloadable multi-sheet workbook can be generated from the source spreadsheets; keep exact manufacturer part numbers and mark unconfirmed values as `TBD`.

## 11. Safety, testing and responsible development

This is an engineering research project, not a flight-ready aircraft. Before any powered or flight testing, the relevant electrical, mechanical, firmware and operational systems require appropriate independent checks and controlled validation.

- Verify component ratings and power-system compatibility from datasheets.
- Review PCB fabrication outputs and electrical checks for each board revision.
- Treat propeller and motor assemblies as hazardous during powered testing.
- Keep software, firmware and hardware revisions traceable.
- Follow applicable local drone regulations and appropriate supervision.
- Do not infer flight readiness from CAD renders, successful inference or an assembled prototype.

## Design Files

This section contains the PCB design files, 3D model exports, and CAD source files for the Aero-MAP project.

### 12. PCB Source Files

The flight controller PCB design is provided in KiCad format.

STEP files for the modeled components and airframe are included for viewing and mechanical integration.

13. CAD Source Files

The original editable CAD designs can be accessed through the link below.

- **CAD source:** https://a360.co/4A5wQ6C

These files provide access to the underlying mechanical designs and allow further inspection and modification.

## 14. Acknowledgements and references

Aero-MAP builds on external software, models, datasets and engineering references. The project will credit the original Tinkercad drone model creator and link the exact public model once that URL is recorded. The Android perception work references UrbanOmniDetect / UrbanOmniDetect-2; the supplied project reference displays AGPL-3.0, so upstream attribution and license obligations must be preserved when distributing adapted code or assets.

Also document the versions and sources used for LingBot-Map, YOLO/ONNX Runtime, Android camera APIs and any third-party CAD components. A public reference model is not automatically public domain; follow its stated license and attribution requirements.

## 15. License

No repository-wide license has been selected yet. Until a license is added, the contents remain subject to their respective rights holders; public visibility does not automatically grant permission to reuse the code, designs or media.
