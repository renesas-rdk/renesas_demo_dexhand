# Renesas Demo DexHand

This package provides launch files and configurations for demonstrating dexterous hand control on Renesas platforms. It integrates vision-based pose estimation with both virtual and physical hand control.

The package supports two Renesas targets, selected at build time by the
`PRODUCT` variable (environment or `-DPRODUCT=...`): **V2H** (RZ/V2H, DRP-AI
hand landmark estimation) and **V4H** (R-Car V4H, `rcar_pose_estimation`
YOLOX + MediaPipe cascade). CMake fails with an error if `PRODUCT` is unset,
and only the demo launch files matching the selected platform are installed.

## Overview

The Renesas Demo DexHand package enables:
- Hand landmark estimation and interpretation
- Simultaneous control of virtual and physical dexterous hands
- Support visualization through Foxglove Studio

## ROS2 Package Dependencies

### Base Packages
| Package Name | Description |
|---------------|-------------|
| `arm_hand_control` | Core control logic for the dexterous hand. |
| `foxglove_keypoint_publisher` | Publishes keypoints for visualization in Foxglove Studio. |
| `ros_gst_image_bridge` | Encodes the camera feed with overlays for R365 WHIP streaming and compressed video publishing. **V2H only.** |
| `renesas_demo_dexhand` | Main demo package integrating DexHand functionalities on RZ/V2H and R-Car V4H. |

The platform-specific rows below are declared in `package.xml` with
`condition="$PRODUCT == '...'"`, so rosdep resolution also follows the
selected platform.

### Model Zoo

#### Base Models
| Package Name | Description |
|---------------|-------------|
| `rzv_model` | AI model abstractions and implementations for RZ/V MPU platforms. |
| `rzv_model_utils_ros2` | Collection of helper functions for integrating AI models into ROS 2 applications. |

#### Hand Models
| Package Name | Description |
|---------------|-------------|
| `rzv_yolox` | YOLOX object detection models optimized for RZ/V processors with DRP-AI acceleration. |

#### Landmark Models
| Package Name | Description |
|---------------|-------------|
| `rzv_mediapipe` | MediaPipe-based pose detection models optimized for RZ/V with DRP-AI support. |
| `rzv_rtmpose` | RTMPose-based pose detection models optimized for RZ/V with DRP-AI support. |
| `rzv_hrnetv2` | HRNetV2-based pose detection models optimized for RZ/V with DRP-AI support. |

#### Application
| Package Name | Description | Platform |
|---------------|-------------|----------|
| `rzv_pose_estimation` | Hand landmark estimation for RZ/V platforms (DRP-AI). | V2H |
| `rcar_pose_estimation` | YOLOX + MediaPipe cascade pose estimation for R-Car V4H (DSP). | V4H |

### Inspire RH56 Hand Packages

| Package Name | Description |
|--------------|-------------|
| `inspire_rh56_hand_description` | URDF and mesh models for the Inspire RH56 dexterous hand. |
| `inspire_rh56_hand_ros2_control` | ros2_control configuration and hardware interface for the Inspire RH56 hand. |
| `inspire_rh56_hand_bringup` | Launch files to start the Inspire RH56 hand system, including controllers and visualization. |

### Inspire RH56E2 Hand Packages

| Package Name | Description |
|--------------|-------------|
| `inspire_rh56e2_hand_description` | URDF and mesh models for the Inspire RH56E2 dexterous hand. |
| `inspire_rh56e2_hand_ros2_control` | ros2_control configuration and hardware interface for the Inspire RH56E2 hand. |
| `inspire_rh56e2_hand_bringup` | Launch files to start the Inspire RH56E2 hand system, including controllers and visualization. |

### Ruiyan RH2 DexHand Demo
| Package Name | Description |
|--------------|-------------|
| `ruiyan_rh2_hand_description` | URDF and mesh models for the Ruiyan RH2 dexterous hand. |
| `ruiyan_rh2_hand_ros2_control` | ros2_control configuration and hardware interface for the Ruiyan RH2 hand. |
| `ruiyan_rh2_hand_bringup` | Launch files to start the Ruiyan RH2 hand system, including controllers and visualization. |

## Prerequisites
### Hardware Requirements:
- USB camera for hand tracking
- Optional: Inspire RH56 DexHand (for physical hand demo)
- Optional: Inspire RH56E2 DexHand (for physical hand demo)
- Optional: RuiYan RH2 DexHand (for physical hand demo)

## Quick Setup Guide
### Build the dexhand demo application

Install the packages listed in [ROS2 Package Dependencies](#ros2-package-dependencies) and refer to the **ROS2 Application Development/Cross-build the ROS2 Application** in the **RZ/V2H Robotic Development Kit User Manual** documentation to build and compile and deploy them.

The `PRODUCT` variable is exported by default in the cross-compilation
environment, so `cross-colcon-build` does not require `-DPRODUCT=...` on the
command line:

```bash
cross-colcon-build --packages-up-to renesas_demo_dexhand
```

Because the installed launch-file set depends on `PRODUCT`, remove the previous
`build/` and `install/` trees for this package when switching platforms —
colcon does not prune files an earlier build installed.

Additionally, **native builds using `colcon`** are still supported.

For more details, please refer to the official ROS 2 guide: [Using colcon to build packages](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html)

### Install the package dependencies
After completing Step 2 above, deploy the `install` folder to the target board if you are using the cross-build method.

Use `rosdep` to install all required dependencies on the target board:
```bash
# Chane the directory to your ROS2 workspace
cd <your_ros2_ws>

# Install dependencies for the following common packages
rosdep install --from-paths install/*/share -y -r --ignore-src
```

### Load the workspace
You must source the setup script to make the packages visible to ROS:
```bash
# Source ROS2 in the current shell
source /opt/ros/jazzy/setup.bash

source install/setup.bash
```

## Run the DexHand demo
### Connect and setup hardware

Connect the USB camera to the RZ/V2H RDK board.

**Optional:** Connect the dexterous hand to the RZ/V2H RDK board if you want to control the real hand.

**Note**: Before running the demo application, please make sure to set up the hardware using the provided setup script.
For detailed instructions, refer to the corresponding hand_bringup package for each hand type.
### Run the Demo

On a V4H board the installed demo launch files carry the `_rcar` suffix — use
`demo_inspire_rh56_hand_rcar.launch.py` in place of
`demo_inspire_rh56_hand.launch.py`, and so on. The launch arguments are the
same on both platforms.

To launch the virtual hands demo:

```bash
# For Inspire RH56 hand
ros2 launch renesas_demo_dexhand demo_inspire_rh56_hand.launch.py use_mock_hardware:=true

# For Inspire RH56E2 hand
ros2 launch renesas_demo_dexhand demo_inspire_rh56e2_hand.launch.py use_mock_hardware:=true

# For Ruiyan RH2 hand
ros2 launch renesas_demo_dexhand demo_ruiyan_rh2_hand.launch.py use_mock_hardware:=true
```

To launch the physical Inspire RH56 hand control demo:

```bash
ros2 launch renesas_demo_dexhand demo_inspire_rh56_hand.launch.py use_mock_hardware:=false video_device:=/dev/video0 serial_port:=/dev/ttyUSB0
```

To launch the physical Inspire RH56E2 hand control demo:

```bash
ros2 launch renesas_demo_dexhand demo_inspire_rh56e2_hand.launch.py use_mock_hardware:=false video_device:=/dev/video0 serial_port:=/dev/ttyUSB0
```

To launch the physical Inspire RH56E2 hand control demo with R365 streaming:

```bash
ros2 launch renesas_demo_dexhand demo_inspire_rh56e2_hand_r365.launch.py use_mock_hardware:=false video_device:=/dev/video0 serial_port:=/dev/ttyUSB0
```

Set `enable_whip:=false` to disable the WHIP uplink while still publishing `/hand_camera/compressed_video`.

To launch the physical RuiYan RH2 hand control demo:

```bash
ros2 launch renesas_demo_dexhand demo_ruiyan_rh2_hand.launch.py use_mock_hardware:=false video_device:=/dev/video0 can_interface:=can2
```

### Demo operation

Based on your hand gesture shown in front of the camera, the dexterous hand will mimic your hand movements.

### Launch Arguments
- `video_device`: Specify the camera device (default: `/dev/video0`)
- `landmark_model_type`: Type of hand landmark model to use (default: `mediapipe_hand_landmark`, others: `rtmpose_hand`, `hrnetv2_hand_landmark`)
- `serial_port`: Serial port for the physical Inspire RH56 DexHand (default: `/dev/ttyUSB0`)
- `can_interface`: CAN interface for the physical RuiYan RH2 DexHand (default: `can2`)
- `hand_speed`: Target motor speed for all joints, 0-1000 (default: `1000`)
- `hand_side`: Which hand to control: `left` or `right` (default: `left`; R365 Inspire RH56E2 launch default: `right`)
- `use_mock_hardware`: Set to `true` for simulation/testing without physical hardware
- `camera_image_qos_reliability`: Camera publisher reliability for R365 launch files (default: `best_effort`)
- `channel_id`: WHIP channel suffix used when an endpoint is generated from `streaming.env` (default: `1`)
- `whip_endpoint`: Explicit WHIP endpoint override for R365 streaming (default: generated from `DEVICE_UUID`, `WHIP_PROXY_PORT`, and `channel_id`)
- `enable_whip`: Enable or disable the R365 WHIP uplink (default: `true`)
- `compressed_video_topic`: Topic for the encoded H.264 stream published as `sensor_msgs/msg/CompressedImage` (default: `/hand_camera/compressed_video`)
- `target_bitrate`: H.264 encoder target bitrate in bits per second (default: `1500000`)
- `framerate`: Target camera capture framerate for R365 launch files (default: `30/1`)
- `max_input_framerate`: Optional input framerate limiter before encoding; `0.0` disables limiting (default: `0.0`)

## R365 Hand Detection Statistics

The R365 launch file remaps hand landmark inference timing to `/hand_landmark_estimation/inference_timing`. The Fluent Bit ROS bridge configuration is installed at:

```bash
install/renesas_demo_dexhand/share/renesas_demo_dexhand/config/fluentbit_ros_bridge.yaml
```

It publishes the first three timing values from `/hand_landmark_estimation/inference_timing` to `/var/log/r365/dexhand_hand_yolox_detection.jsonl` with `source=renesas_demo_dexhand` and `stage=hand_yolox_detection`.

When `whip_endpoint` is empty, the launch file reads `/etc/r365-streaming/streaming.env` and generates a local proxy endpoint from `DEVICE_UUID`, `WHIP_PROXY_PORT`, and `channel_id`. Start `r365-whip-stunnel.service` before launching when using the generated endpoint.

## Launch Files

| Launch file | Platform | Purpose |
|---|---|---|
| `demo_inspire_rh56_hand.launch.py` | V2H | Camera + `rzv_pose_estimation` hand landmark estimation driving an Inspire RH56 hand. |
| `demo_inspire_rh56_hand_rcar.launch.py` | V4H | Same demo with the perception node swapped to `rcar_pose_estimation` (`yolox_mediapipe_pose_estimation`). |
| `demo_inspire_rh56e2_hand.launch.py` | V2H | As above, for the Inspire RH56E2 hand. |
| `demo_inspire_rh56e2_hand_rcar.launch.py` | V4H | As above, for the Inspire RH56E2 hand. |
| `demo_inspire_rh56e2_hand_r365.launch.py` | V2H | Inspire RH56E2 demo with R365 WHIP streaming and telemetry. |
| `demo_ruiyan_rh2_hand.launch.py` | V2H | As above, for the Ruiyan RH2 hand. |
| `demo_ruiyan_rh2_hand_rcar.launch.py` | V4H | As above, for the Ruiyan RH2 hand. |
| `gesture_to_inspire_rh56_hand.launch.py` | both | Replays pre-defined gestures to the hand; no perception, so identical on both platforms. |
| `gesture_to_inspire_rh56e2_hand.launch.py` | both | As above, for the Inspire RH56E2 hand. |
| `gesture_to_ruiyan_rh2_hand.launch.py` | both | As above, for the Ruiyan RH2 hand. |

Only the demo launch files matching the build-time `PRODUCT` are installed, so
on a V4H board the `demo_*` files are the `_rcar` ones. The two variants of a
demo differ only in the camera pixel format, the perception node and its
parameters, and the topic namespace that node publishes under
(`/hand_landmark_estimation/*` on V2H, `/pose_estimation/*` on V4H); the
hand-control and visualization halves are identical.

### demo_inspire_rh56_hand.launch.py
 
This launch file extends the virtual hand demo to also control a physical Inspire RH56 dexterous hand:
 
```
PIPELINE:
camera → hand landmark estimation → hand landmark/gesture interpreters
  → ros2_control position controller → joint_state_broadcaster → urdf visualization + real hand control
 
TOPIC FLOW:
- Camera publishes: /image_raw
- Hand landmark estimation subscribes to: /image_raw
  publishes: /hand_landmark_estimation/bounding_box, /hand_landmark_estimation/hand_landmarks
- Visualization nodes subscribe to landmarks/bbox and publish: /bbox_visualization, /landmarks_visualization
- Hand interpreters subscribe to: /hand_landmark_estimation/hand_landmarks
  publish: /inspire_rh56_hand_joint_position_controller/commands
- ros2_control position controller subscribes to: /inspire_rh56_hand_joint_position_controller/commands
- joint_state_broadcaster publishes: /joint_states
- URDF publishers subscribe to: /joint_states for hand visualization
```
 
Components included in this launch file:
1. **Robot Bringup** (`inspire_rh56_hand_bringup`): Initializes ros2_control with the Inspire RH56 joint position controller and joint state broadcaster; connects to the physical hand via serial port
2. **Camera Node**: Captures video input for hand tracking via V4L2
3. **Hand Landmark Estimation**: Detects hands and extracts landmark points from the camera feed
4. **Visualization Nodes**: Create bounding box and landmark visual representations for Foxglove Studio
5. **Hand Gesture Interpreter**: Controls the hand using discrete gesture recognition
6. **Hand Landmark Interpreter**: Alternative control method mapping continuous landmark positions directly to joint commands
 
### demo_inspire_rh56e2_hand.launch.py
 
This launch file extends the virtual hand demo to also control a physical Inspire RH56E2 dexterous hand:
 
```
PIPELINE:
camera → hand landmark estimation → hand landmark/gesture interpreters
  → ros2_control position controller → joint_state_broadcaster → urdf visualization + real hand control
 
TOPIC FLOW:
- Camera publishes: /image_raw
- Hand landmark estimation subscribes to: /image_raw
  publishes: /hand_landmark_estimation/bounding_box, /hand_landmark_estimation/hand_landmarks
- Visualization nodes subscribe to landmarks/bbox and publish: /bbox_visualization, /landmarks_visualization
- Hand interpreters subscribe to: /hand_landmark_estimation/hand_landmarks
  publish: /inspire_rh56e2_hand_joint_position_controller/commands
- ros2_control position controller subscribes to: /inspire_rh56e2_hand_joint_position_controller/commands
- joint_state_broadcaster publishes: /joint_states
- URDF publishers subscribe to: /joint_states for hand visualization
```
 
Components included in this launch file:
1. **Robot Bringup** (`inspire_rh56e2_hand_bringup`): Initializes ros2_control with the Inspire RH56E2 joint position controller and joint state broadcaster; connects to the physical hand via serial port
2. **Camera Node**: Captures video input for hand tracking via V4L2
3. **Hand Landmark Estimation**: Detects hands and extracts landmark points from the camera feed
4. **Visualization Nodes**: Create bounding box and landmark visual representations for Foxglove Studio
5. **Hand Gesture Interpreter**: Controls the hand using discrete gesture recognition
6. **Hand Landmark Interpreter**: Alternative control method mapping continuous landmark positions directly to joint commands

### demo_inspire_rh56e2_hand_r365.launch.py

This launch file extends `demo_inspire_rh56e2_hand.launch.py` with R365 video streaming. It keeps the same hand control path, publishes compressed H.264 video on `/hand_camera/compressed_video`, and can send the overlaid camera stream to a local R365 WHIP endpoint.

The launch file also remaps the hand landmark inference timing topic to `/hand_landmark_estimation/inference_timing` so Fluent Bit can publish hand detection statistics.

### demo_ruiyan_rh2_hand.launch.py
 
This launch file extends the virtual hand demo to also control a physical RuiYan RH2 dexterous hand:
 
```
PIPELINE:
camera → hand landmark estimation → hand landmark/gesture interpreters
  → ros2_control position controller → joint_state_broadcaster → urdf visualization + real hand control
 
TOPIC FLOW:
- Camera publishes: /image_raw
- Hand landmark estimation subscribes to: /image_raw
  publishes: /hand_landmark_estimation/bounding_box, /hand_landmark_estimation/hand_landmarks
- Visualization nodes subscribe to landmarks/bbox and publish: /bbox_visualization, /landmarks_visualization
- Hand interpreters subscribe to: /hand_landmark_estimation/hand_landmarks
  publish: /ruiyan_rh2_hand_joint_position_controller/commands
- ros2_control position controller subscribes to: /ruiyan_rh2_hand_joint_position_controller/commands
- joint_state_broadcaster publishes: /joint_states
- URDF publishers subscribe to: /joint_states for hand visualization
```
 
Components included in this launch file:
1. **Robot Bringup** (`ruiyan_rh2_hand_bringup`): Initializes ros2_control with the RuiYan RH2 joint position controller and joint state broadcaster; connects to the physical hand via CAN interface
2. **Camera Node**: Captures video input for hand tracking via V4L2
3. **Hand Landmark Estimation**: Detects hands and extracts landmark points from the camera feed
4. **Visualization Nodes**: Create bounding box and landmark visual representations for Foxglove Studio
5. **Hand Gesture Interpreter**: Controls the hand using discrete gesture recognition
6. **Hand Landmark Interpreter**: Alternative control method mapping continuous landmark positions directly to joint commands

## Visualization with Foxglove Studio

The demo can be visualized using Foxglove Studio by connecting to the Foxglove Bridge websocket.

#### Using the Preset Layout

For the best visualization experience, a preset panel layout is provided:

1. Start Foxglove Studio
2. Connect to the Foxglove Bridge websocket (typically `ws://localhost:8765`)
3. Click on "Layouts" in the top menu
4. Select "Import layout from file"
5. Navigate to the `config/foxglove/demo_dexhand.json` file in the renesas_demo_dexhand package
6. Click "Open" to load the preset layout

For the R365 launch, import `config/foxglove/demo_dexhand_r365.json` instead. It uses `/hand_camera/compressed_video` for the camera panel.

The preset layout provides:
- Camera view with hand landmark overlays
- 3D visualization of the virtual hands
- Joint state monitoring panels
- Custom panels configured specifically for the dexterous hand demo

This layout ensures all the necessary visualization components are properly set up without manual configuration.

#### Demo Visualization

![Foxglove Studio Demo visualization for DexHand](images/demo_dexhand.jpg)

The image above shows the Foxglove Studio interface with the preset layout loaded, displaying the camera feed with hand landmark overlays and the 3D visualization of the virtual hands.

#### Troubleshooting

- Palm Orientation Matters: For optimal detection, make sure the front of the palm faces the camera directly and vertically. Angled hands may reduce accuracy.
- Image Lag in Foxglove Studio: If you experience lag or frozen image streams, simply restart Foxglove Studio.
- 3D Hand Model Not Showing: Sometimes, the 3D hand visualization may not appear properly. In such cases, restart the application (either the demo app or visualization tool).

## License
Apache License 2.0
