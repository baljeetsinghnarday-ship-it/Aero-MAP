# AeroMap system overview

## Purpose
AeroMap combines a smartphone sensing payload, computer-vision and 3D-reconstruction software, a custom airframe and custom electronics.

## Data path
1. The phone captures video and available sensor metadata.
2. The Android perception pipeline runs or prepares YOLO-based human/object detection.
3. Video is processed by LingBot-Map for depth and camera-pose/3D reconstruction experiments.
4. Outputs are visualized and compared across capture sessions.
5. Camera switching and metadata capture are developed toward repeatable, KITTI-oriented datasets.

## Engineering subsystems
- Android: camera, sensor, GPS and inference integration.
- AI: YOLO and LingBot-Map.
- Visualization: Viser and supporting tools.
- Hardware: flight controller, ESC and power electronics.
- Mechanical: airframe, phone mount, landing gear and propeller.
- Propulsion: motors, propellers and battery.

## Interfaces to document
For each interface, record its signal/data format, units, sample rate, timestamp convention, connector/API and verification method.

- Phone to host computer / processing pipeline.
- Camera frames to YOLO.
- Camera frames to LingBot-Map.
- Camera and IMU timestamps.
- GPS and trajectory metadata.
- Flight controller to ESC interface.
- Battery and power distribution to electronics.

## Open questions
- Final camera selection and calibration format.
- Camera/IMU timestamp synchronization method.
- Exact sensor part numbers and bus assignments.
- Flight-controller firmware architecture.
- ESC implementation and interface.
- Verified power budget for the 4S battery system.
- Dataset export format and target KITTI compatibility requirements.
