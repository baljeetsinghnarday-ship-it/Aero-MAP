# Aero-MAP data flow

## Capture
The phone records video and, where available, camera identity, frame timestamps, calibration, GPS and motion-sensor metadata.

## Android perception
The Android YOLO pipeline processes image input for human and general object detection. Record the model version, input resolution, labels and inference runtime with each experiment.

## 3D reconstruction
LingBot-Map processes selected video frames to estimate depth and camera poses. The current workflow decodes camera-to-world extrinsics and intrinsics, then projects depth samples into a world-coordinate point cloud.

## Visualization
Viser displays the source video alongside the progressively accumulated point cloud. The current sparse demonstration uses sampled reconstruction frames; video playback across the full clip should not be confused with dense per-frame 3D reconstruction.

## Hardware integration
The custom flight controller, ESCs, power distribution, motors, propellers, airframe and phone mount form the physical platform. Document interfaces and revisions as each subsystem is integrated.
