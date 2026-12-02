---
doc:
  quadrant: reference
  verified_on: "software 1.8.0.9, both boards"
---
# ROS interfaces

This page list out ROS 2 interfaces on COSMO, this includes topics, services, actions, nodes, message types and frames. 
### FYI:
- COSMO runs ROS 2 Humble
- How to load the message types: [[software_overview#Load the Booster message types]]. 
- How to connect to the ROS 2 graph: [[software_overview#ROS 2 environment]]. 
- Request and response calls: [[rpc_api]].
- Further documentation: [Booster SDK ROS interface Github page](https://github.com/BoosterRobotics/booster_robotics_sdk_ros2) 

## Topics

| Topic | Type | Publisher | QoS (publisher) | `frame_id` | Description |
|---|---|---|---|---|---|
| `/battery_state` | `booster_interface/msg/BatteryState` | `device_gateway` (x86) | RELIABLE / TRANSIENT_LOCAL | [UNKNOWN] | Battery voltage, current and charge. No message arrives while COSMO is on mains; [UNKNOWN] whether messages arrive on battery. Fields: [[hardware-overview#Power and battery]]. |
| `/booster/agent/system/telemetry_msg` | `std_msgs/msg/String` | [UNKNOWN] | [UNKNOWN] | n/a | [INFERENCE] Telemetry of the agent manager, by its name. |
| `/booster/audio/connect_bluetooth_deviceReq`<br>`/booster/audio/connect_bluetooth_deviceResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/destroy_capture_streamReq`<br>`/booster/audio/destroy_capture_streamResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/destroy_playerReq`<br>`/booster/audio/destroy_playerResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/destroy_recorderReq`<br>`/booster/audio/destroy_recorderResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/disconnect_bluetooth_deviceReq`<br>`/booster/audio/disconnect_bluetooth_deviceResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/forget_bluetooth_deviceReq`<br>`/booster/audio/forget_bluetooth_deviceResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/get_bluetooth_devicesReq`<br>`/booster/audio/get_bluetooth_devicesResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/get_capture_stream_infoReq`<br>`/booster/audio/get_capture_stream_infoResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/get_devicesReq`<br>`/booster/audio/get_devicesResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/get_doa_angleReq`<br>`/booster/audio/get_doa_angleResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call: direction of arrival of sound at the microphones. [UNKNOWN] Request and response format. |
| `/booster/audio/get_player_infoReq`<br>`/booster/audio/get_player_infoResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/get_recorder_infoReq`<br>`/booster/audio/get_recorder_infoResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/get_system_muteReq`<br>`/booster/audio/get_system_muteResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/get_system_volumeReq`<br>`/booster/audio/get_system_volumeResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/init_capture_streamReq`<br>`/booster/audio/init_capture_streamResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/init_playerReq`<br>`/booster/audio/init_playerResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/init_recorderReq`<br>`/booster/audio/init_recorderResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/pause_capture_streamReq`<br>`/booster/audio/pause_capture_streamResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/pause_playerReq`<br>`/booster/audio/pause_playerResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/pause_recorderReq`<br>`/booster/audio/pause_recorderResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/register_clientReq`<br>`/booster/audio/register_clientResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/reset_playerReq`<br>`/booster/audio/reset_playerResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/send_pcm_dataReq`<br>`/booster/audio/send_pcm_dataResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/set_preferred_deviceReq`<br>`/booster/audio/set_preferred_deviceResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/set_system_muteReq`<br>`/booster/audio/set_system_muteResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/set_system_volumeReq`<br>`/booster/audio/set_system_volumeResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/set_volumeReq`<br>`/booster/audio/set_volumeResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/start_bluetooth_scanReq`<br>`/booster/audio/start_bluetooth_scanResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/start_capture_streamReq`<br>`/booster/audio/start_capture_streamResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/start_playerReq`<br>`/booster/audio/start_playerResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/start_recorderReq`<br>`/booster/audio/start_recorderResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/stop_bluetooth_scanReq`<br>`/booster/audio/stop_bluetooth_scanResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/stop_capture_streamReq`<br>`/booster/audio/stop_capture_streamResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/stop_playerReq`<br>`/booster/audio/stop_playerResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster/audio/stop_recorderReq`<br>`/booster/audio/stop_recorderResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Audio call. [UNKNOWN] Request and response format. |
| `/booster_hand` | `booster_msgs/msg/HandDdsMsg` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | Hand command or state. Cannot be decoded: no definition on the robot. |
| `/booster_hand_data` | `booster_interface/msg/HandReplyData` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | Hand data. [UNKNOWN] Content. |
| `/booster_hand_touch_data` | `booster_interface/msg/HandTouchData` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | Hand touch sensors. [UNKNOWN] Content. |
| `/booster_process_state` | `booster_interface/msg/RobotProcessStateMsg` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] Content. |
| `/booster_sound` | `booster_msgs/msg/BinaryData` | [UNKNOWN] | [UNKNOWN] | n/a | [UNKNOWN] Content. |
| `/booster_video_stream` | `sensor_msgs/msg/CompressedImage` | none | [UNKNOWN] | [UNKNOWN] | No publisher: Booster's video-stream service is disabled. Use `/boostercamera/head/rgb`. |
| `/boostercamera/camera/aligned_depth_to_color/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | [UNVERIFIED] Holds no data. |
| `/boostercamera/camera/aligned_depth_to_color/image_raw/compressedDepth` | `sensor_msgs/msg/CompressedImage` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | [UNVERIFIED] Holds no data. |
| `/boostercamera/camera/aligned_depth_to_color/image_raw/theora` | `theora_image_transport/msg/Packet` | `/boostercamera/camera` (Orin) | [UNKNOWN] | n/a | |
| `/boostercamera/camera/color/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | [UNVERIFIED] Holds no image. |
| `/boostercamera/camera/color/image_raw/compressedDepth` | `sensor_msgs/msg/CompressedImage` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | |
| `/boostercamera/camera/color/image_raw/theora` | `theora_image_transport/msg/Packet` | `/boostercamera/camera` (Orin) | [UNKNOWN] | n/a | |
| `/boostercamera/camera/color/metadata` | `realsense2_camera_msgs/msg/Metadata` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | |
| `/boostercamera/camera/depth/camera_info` | `sensor_msgs/msg/CameraInfo` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | [INFERENCE] Calibration of the unaligned depth image. |
| `/boostercamera/camera/depth/image_rect_raw` | `sensor_msgs/msg/Image` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | [INFERENCE] Depth image as the sensor sees it, not aligned to colour; the depth sensor runs at 848x480. |
| `/boostercamera/camera/depth/image_rect_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | |
| `/boostercamera/camera/depth/image_rect_raw/compressedDepth` | `sensor_msgs/msg/CompressedImage` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | Unaligned depth, compressed. Carries data. |
| `/boostercamera/camera/depth/image_rect_raw/theora` | `theora_image_transport/msg/Packet` | `/boostercamera/camera` (Orin) | [UNKNOWN] | n/a | |
| `/boostercamera/camera/depth/metadata` | `realsense2_camera_msgs/msg/Metadata` | `/boostercamera/camera` (Orin) | [UNKNOWN] | [UNKNOWN] | |
| `/boostercamera/camera/extrinsics/depth_to_color` | `realsense2_camera_msgs/msg/Extrinsics` | `/boostercamera/camera` (Orin) | [UNKNOWN] | n/a | Transform from the depth sensor to the colour sensor. [UNKNOWN] Values. |
| `/boostercamera/head/depth` | `sensor_msgs/msg/Image` | `/boostercamera/camera` (Orin) | RELIABLE / TRANSIENT_LOCAL | [UNKNOWN] | Depth image aligned to colour, `16UC1`, 1280x720. [UNKNOWN] Depth unit. No point cloud topic exists: the driver's `pointcloud.enable` is `false`. Camera data: [[hardware-overview#Head RGB-D camera]]. |
| `/boostercamera/head/depth/camera_info` | `sensor_msgs/msg/CameraInfo` | `/boostercamera/camera` (Orin) | [UNKNOWN] | `head_color_optical_frame` | Same values as the colour `camera_info`. |
| `/boostercamera/head/rgb` | `sensor_msgs/msg/Image` | `/boostercamera/camera` (Orin) | RELIABLE / TRANSIENT_LOCAL | [UNKNOWN] | Colour image, `rgb8`, 1280x720. Too large for Wi-Fi as raw images, see [[system-architecture#How data travels]]. |
| `/boostercamera/head/rgb/camera_info` | `sensor_msgs/msg/CameraInfo` | `/boostercamera/camera` (Orin) | [UNKNOWN] | `head_color_optical_frame` | Intrinsics: [[hardware-overview#Head RGB-D camera]]. |
| `/button_event` | `booster_interface/msg/ButtonEventMsg` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] Which buttons. |
| `/CameraApiTopicReq`<br>`/CameraApiTopicResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Request/response pair for camera calls, see [[rpc_api]]. [UNKNOWN] The calls. |
| `/cmd_vel` | not present | | | | Not on COSMO. To walk, send the `Move` call on `/LocoApiTopicReq` or `/booster_rpc_service`, see [[rpc_api]]. |
| `/daemon_locomotionReq`<br>`/daemon_locomotionResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | [INFERENCE] Request/response pair for the walking controller, by its name. [UNKNOWN] The calls. |
| `/device_gateway` | `booster_interface/msg/RobotStatusDdsMsg` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] Content. |
| `/diagnostics` | not present | | | | Not on COSMO. Booster's programs publish no `diagnostic_msgs`. |
| `/enter_safe_mode` | `booster_msgs/msg/BinaryData` | `device_gateway` (x86) | [UNKNOWN] | n/a | Read by `server_motion`. [UNKNOWN] Content and what triggers safe mode. Do not publish on it. |
| `/fall_down` | `booster_interface/msg/FallDownState` | `motion` (x86) | RELIABLE / TRANSIENT_LOCAL | n/a | Fall state. Constants in [Message types](#message-types). |
| `/fall_down_recovery_state` | `booster_interface/msg/RawBytesMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Raw bytes. [UNKNOWN] Content. |
| `/handeye_calib/feedback/image` | `sensor_msgs/msg/CompressedImage` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | Hand-eye calibration. Booster's calibration service is disabled. |
| `/handeye_calib/reload_camera_extrinsics` | `booster_interface/msg/RawBytesMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Hand-eye calibration. Booster's calibration service is disabled. |
| `/HandEyeCalibApiTopicReq`<br>`/HandEyeCalibApiTopicResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Request/response pair for hand-eye calibration. Booster's calibration service is disabled. |
| `/head_pose` | `geometry_msgs/msg/Pose` | [UNKNOWN] | [UNKNOWN] | n/a | [UNKNOWN] Reference frame. |
| `/head_pose_stamped` | `geometry_msgs/msg/PoseStamped` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | |
| `/imu/data` | `sensor_msgs/msg/Imu` | `motion` (x86) | RELIABLE / TRANSIENT_LOCAL | `trunk` | Covariance arrays empty. At rest `linear_acceleration.z` is 9.79; [INFERENCE] gravity is included. |
| `/joint_ctrl` | `booster_interface/msg/LowCmd` | none while idle | Subscriber: BEST_EFFORT / VOLATILE | n/a | **Moves the robot.** Joint commands, read by `motion`. Fields in [Message types](#message-types). [UNKNOWN] In which mode `motion` obeys it, the rate it needs and what happens when commands stop. |
| `/joint_states` | `sensor_msgs/msg/JointState` | `motion` (x86) | [UNKNOWN] | [UNKNOWN] | 23 joints; names and order: [[hardware-overview#Actuators and joints]]. [UNKNOWN] Units and sign conventions. |
| `/joy` | `sensor_msgs/msg/Joy` | `/joy_node` (x86) | [UNKNOWN] | [UNKNOWN] | F710 gamepad, see [[control_with_joystick]]. |
| `/joy/set_feedback` | `sensor_msgs/msg/JoyFeedback` | none while idle | [UNKNOWN] | n/a | Read by `/joy_node`. |
| `/kick_ball` | `brain/msg/Kick` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | Soccer. Cannot be decoded: no definition on the robot. |
| `/light_control` | `booster_interface/msg/LightControlMsg` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | Sets the lights. [UNKNOWN] Fields. |
| `/light_status` | `booster_interface/msg/RawBytesMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Raw bytes. [UNKNOWN] Content. |
| `/LightControlApiTopicReq`<br>`/LightControlApiTopicResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Request/response pair for the lights, see [[rpc_api]]. |
| `/LocoApiOperationEvent` | `booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Has no `Req` topic. [UNKNOWN] Content. |
| `/LocoApiTopicReq`<br>`/LocoApiTopicResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | `Req`: 10 publishers: `/booster_agent_manager` (2), `/com_boosterobotics_default` (1), `server_motion` (3), `/loco_rpc_bridge` (1), 3 [UNKNOWN]. `Resp`: `motion` (x86) | [UNKNOWN] | n/a | **Moves the robot.** Walking, modes and the other Loco calls, read by `motion`. Calls and their behaviour: [[rpc_api]]. |
| `/low_state` | `booster_interface/msg/LowState` | `motion` (x86) | RELIABLE / TRANSIENT_LOCAL | n/a | IMU and motor state. Fields in [Message types](#message-types). |
| `/motion_state` | `booster/msg/MotionState` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | Cannot be decoded: no definition on the robot. |
| `/odom` | `nav_msgs/msg/Odometry` | [UNKNOWN] | [UNKNOWN] | `odom`, child `trunk` | All covariances 0.0. [UNKNOWN] Drift, and whether it can be reset. |
| `/odometer_state` | `booster_interface/msg/Odometer` | `motion` (x86) | [UNKNOWN] | n/a | Planar position `x`, `y`, `theta`. [UNKNOWN] Relation to `/odom`. |
| `/parameter_events` | `rcl_interfaces/msg/ParameterEvent` | every ROS node | [UNKNOWN] | n/a | Standard ROS 2. |
| `/prone_body_control_status` | `booster_interface/msg/ProneBodyControlStatus` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] Content. |
| `/record_upload` | `booster_msgs/msg/BinaryData` | [UNKNOWN] | [UNKNOWN] | n/a | [UNKNOWN] Content. |
| `/remote_controller_state` | `booster_interface/msg/RemoteControllerState` | `remote_controller` and `device_gateway` (x86) | [UNKNOWN] | [UNKNOWN] | Gamepad state as Booster reads it, see [[control_with_joystick]]. |
| `/robocup_behavior_status` | `booster_interface/msg/RobocupBehaviorStatus` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [INFERENCE] Soccer, by its name. |
| `/robot_description` | not present | | | | Not on COSMO: Booster's `robot_state_publisher` service is disabled. |
| `/robot_replay_traj_id` | `booster_interface/msg/RobotReplayTrajID` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] Content. |
| `/robot_state` | `booster_interface/msg/RawBytesMsg` | [UNKNOWN] | [UNKNOWN] | n/a | Raw bytes. [UNKNOWN] Content. Not the same topic as `/robot_states`. |
| `/robot_states` | `booster_interface/msg/RobotStatesMsg` | `motion` (x86) | [UNKNOWN] | n/a | Current mode. Fields in [Message types](#message-types). |
| `/rosout` | `rcl_interfaces/msg/Log` | every ROS node | [UNKNOWN] | n/a | Standard ROS 2. |
| `/scan` | not present | | | | Not on COSMO: it has no LiDAR. |
| `/tf` | `tf2_msgs/msg/TFMessage` | [UNKNOWN] | [UNKNOWN] | see [Frames](#frames) | Head frames only. |
| `/tf_static` | `tf2_msgs/msg/TFMessage` | [UNKNOWN] | [UNKNOWN] | see [Frames](#frames) | [UNKNOWN] Content. |
| `/trained_traj_status` | `booster_interface/msg/TrainedTrajStatus` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] Content. |
| `/wifi_connectReq`<br>`/wifi_connectResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | [INFERENCE] Changes the Wi-Fi connection, by its name. Do not publish on it. |
| `/zero_pose_setReq`<br>`/zero_pose_setResp` | `booster_msgs/msg/RpcReqMsg`<br>`booster_msgs/msg/RpcRespMsg` | [UNKNOWN] | [UNKNOWN] | n/a | [INFERENCE] Sets the joint zero positions, by its name. Do not publish on it. |

## Services

| Service | Type | Server | Description |
|---|---|---|---|
| `/booster_rpc_service` | `booster_interface/srv/RpcService` | [INFERENCE] `/loco_rpc_bridge` (x86) | **Moves the robot.** Request/response calls to the walking controller, see [[rpc_api]]. Visible from both boards. |
| `/boostercamera/camera/device_info` | `realsense2_camera_msgs/srv/DeviceInfo` | `/boostercamera/camera` (Orin) | [INFERENCE] Camera model, serial number and firmware, by the type name. |
| `/<node>/describe_parameters`, `/<node>/get_parameters`, `/<node>/get_parameter_types`, `/<node>/list_parameters`, `/<node>/set_parameters`, `/<node>/set_parameters_atomically` | `rcl_interfaces/srv/...` | every node in [Nodes](#nodes) | Standard ROS 2 parameter services. |

`booster_interface` also defines the service type `AgentService`; no service of this type was seen. [UNKNOWN] What it is used for.

## Actions

[UNKNOWN] Not checked yet (`ros2 action list`).

## Nodes

Every ROS node Booster installs on COSMO, whether it runs by default or not. Standard ROS 2 Humble packages are left out. Most nodes are started by Booster's service manager from `/opt/booster/config/containerd/config.yaml` (same file on both boards); a service with `enable: false` does not start at boot.

| Node | Board | Package and program | Runs by default | Description |
|---|---|---|---|---|
| `/booster_agent_manager` | Orin | `booster_agent_manager`, `booster_agent_manager_node` | yes | Runs the active Booster agent, see [[software_overview#Booster agents]]. Publishes on `/LocoApiTopicReq`. |
| `/booster_agent_telemetry_manager` | Orin | [INFERENCE] same program as `/booster_agent_manager` | yes | |
| `/boostercamera/camera` | Orin | `realsense2_camera`, `realsense2_camera_node`, started by `booster_camera.launch.py` | yes (service `ros.camera`) | Head camera driver. Settings: [[hardware-overview#Head RGB-D camera]]. |
| `/com_boosterobotics_default` | Orin | `com_boosterobotics_default`, the default Booster agent | yes | Publishes on `/LocoApiTopicReq`. |
| `/joy_node` | x86 | `joy` (stock ROS 2 Humble), `joy_node`, started by `/opt/booster/BoosterShell/start_joystick.sh` | yes | Reads the F710 gamepad. |
| `/loco_rpc_bridge` | x86 | `booster_rpc_bridge`, `rpc_service_node`, started by `rpc_bridge_launch_motion.py` | yes (service `ros.booster.rpc_bridge.motion`) | Serves `/booster_rpc_service` and passes the calls to the walking controller, see [[rpc_api]]. |
| `/robot_mode_client` | [UNKNOWN] | [UNKNOWN] | yes | |
| [UNKNOWN] (agents `ai_chat`, `dance_demo`, `soccer`, `teaching`) | Orin | Booster agents, installed as `.agent` files | no: the agent manager runs one agent at a time | Other Booster agents. `soccer` is Booster's soccer agent. [UNKNOWN] Their node names and topics. |
| [UNKNOWN] (package `auto_handeye_calib`) | Orin | `auto_handeye_calib`, `ros_service_node_venv.sh` | no (service `ros.booster.auto_handeye_calib` disabled) | [INFERENCE] Hand-eye calibration; the `/handeye_calib/...` and `/HandEyeCalibApiTopic...` topics belong to it, by their names. |
| [UNKNOWN] (package `booster-cam-receiver`) | both | `booster-cam-receiver` | no (no service starts it) | [UNKNOWN] What it does. |
| [UNKNOWN] (package `booster-video-stream`) | Orin | `booster-video-stream`, started by `booster_video_stream.launch.py` | no (service `ros.booster.video_stream` disabled) | [INFERENCE] Publishes `/booster_video_stream`, by its name. |
| [UNKNOWN] (package `booster_agent_framework_node`) | Orin | `booster_agent_framework_node` | [UNKNOWN] | Part of Booster's agent framework, with `booster_agent_pyruntime`. [UNKNOWN] Whether it runs as a node of its own. |
| [UNKNOWN] (package `booster_rpc_bridge`, perception side) | Orin | `booster_rpc_bridge`, started by `rpc_bridge_launch_perception.py` | no (service `ros.booster.rpc_bridge.perception` disabled) | [UNKNOWN] Which calls it serves. The service lists `rtc_client`, `audio` and `lui` as dependencies. |
| [UNKNOWN] (package `detection`) | Orin | `detection`, `src/detection/yolo_detection.py` | no (service `ros.booster.vision_detection` disabled) | [INFERENCE] YOLO object and face detection; its message types are `detection/msg/...`, see [Message types](#message-types). |
| [UNKNOWN] (package `robot_state_publisher`) | x86 | stock `robot_state_publisher`, started by `/opt/booster/bin/script/launch/robot_state_publisher.launch.py` | no (service `ros.robot_state_publisher` disabled) | [INFERENCE] Would publish `/robot_description` and the whole-body `/tf`. [UNKNOWN] Which URDF it loads. |

- The two boards share one ROS 2 graph, so the node list alone does not show on which board a node runs; the board above comes from the process list, or for services that do not run, from the service's `container` (`motion` = x86, `perception` and `camera` = Orin).
- The Orin also has ROS 2 drivers for cameras that COSMO does not have: `OrbbecSDK_ROS2` (Orbbec) and `zed_wrapper` (ZED).

### Programs without a ROS node

These Booster programs use DDS directly. Their topics can be read with ROS 2 tools. What each program does: [[software_overview#Programs per board]].

| Program | Board | Runs by default | Publishes | Subscribes |
|---|---|---|---|---|
| `audio` | Orin | yes | [UNKNOWN] | [UNKNOWN] |
| `battery_daemon` | Orin | yes | [UNKNOWN] | [UNKNOWN] |
| `booster_camera` | Orin | yes | [UNKNOWN] | [UNKNOWN] |
| `device_gateway` | x86 | yes | `/battery_state`, `/enter_safe_mode`, `/remote_controller_state` | [UNKNOWN] |
| `lui` | Orin | no (service `lui` disabled) | [UNKNOWN] | [UNKNOWN] |
| `motion` | x86 | yes | `/fall_down`, `/imu/data`, `/joint_states`, `/LocoApiTopicResp`, `/low_state`, `/odometer_state`, `/robot_states` | `/joint_ctrl`, `/LocoApiTopicReq` |
| `remote_controller` | x86 | yes | `/remote_controller_state` | [UNKNOWN] |
| `rerun_logger` | x86 | no (service `rerun_logger` disabled) | [UNKNOWN] | [UNKNOWN] |
| `robot_core` | x86 | yes | none: no network socket; [INFERENCE] talks to `motion` through shared memory | none |
| `rs_message` | x86 | yes | [UNKNOWN] | [UNKNOWN] |
| `rtc_client` | Orin | no (service `rtc_client` disabled) | [UNKNOWN] | [UNKNOWN] |
| `server_motion` | x86 | yes | `/LocoApiTopicReq` | `/enter_safe_mode`, `/LocoApiTopicResp`, `/odometer_state` |
| `server_perception` | Orin | yes | [UNKNOWN] | [UNKNOWN] |

- [INFERENCE] The publisher and subscriber lists come from the endpoint GIDs, and they are complete only for the topics checked so far.
- [UNKNOWN] Whether `lui`, `rerun_logger` and `rtc_client` use DDS. `rtc_client` is given a Fast DDS profile in its service entry.

## Packages

ROS 2 packages Booster Robotics installed on COSMO. Standard ROS 2 Humble packages are left out. Paths are relative to `/opt/booster/` unless they start with `/`. The agent packages are not in any sourced workspace; [INFERENCE] the agent manager runs them.

| Package | Board | Install path | Contains | Programs and launch files | Version | Description |
|---|---|---|---|---|---|---|
| `auto_handeye_calib` | Orin | `BoosterAutoHandeyeCalib/install` | node | `ros_service_node_venv.sh` | [UNKNOWN] | [INFERENCE] Hand-eye calibration, by its name. Its service is disabled, see [Nodes](#nodes). |
| `booster-cam-receiver` | both | `ros2/` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] What it does. No service starts it. |
| `booster-video-stream` | both | `ros2/`; Orin also `BoosterRos2/install` | node | launch file `bin/script/launch/booster_video_stream.launch.py` | [UNKNOWN] | [INFERENCE] Publishes `/booster_video_stream`, by its name. Its service is disabled. |
| `booster_agent_framework_node` | Orin | `BoosterAgent/install` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | Part of Booster's agent framework. |
| `booster_agent_interface` | Orin | `BoosterAgent/install` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [INFERENCE] Message or service types of the agent framework, by its name. |
| `booster_agent_manager` | Orin | `BoosterAgent/install` | node | `booster_agent_manager_node`; launch file `launch.py` | [UNKNOWN] | Runs the active Booster agent. |
| `booster_agent_pyruntime` | Orin | `BoosterAgent/install` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | Part of Booster's agent framework. |
| `booster_interface` | both | `ros2/`, `BoosterRos2Interface/install`; Orin also `BoosterAgent/install` | message and service types | none | [UNKNOWN] | 36 messages and the services `AgentService` and `RpcService`, see [Message types](#message-types). [UNKNOWN] Whether the copies are the same. |
| `booster_msgs` | both | `ros2/`, `BoosterRos2/install` | message types | none | [UNKNOWN] | `BinaryData`, `RpcReqMsg`, `RpcRespMsg`. |
| `booster_rpc_bridge` | both | `ros2/`, `BoosterRos2/install` | node | `rpc_service_node`; launch files `rpc_bridge_launch_motion.py`, `rpc_bridge_launch_perception.py` | [UNKNOWN] | Runs `/loco_rpc_bridge`, see [[rpc_api]]. |
| `brain` | Orin | `/opt/booster/booster_agent_data/data/agents/extract/com.boosterobotics.soccer/agent` | node | launch files `launch.py`, `soccer_agent_launch.py` | [UNKNOWN] | Booster's `soccer` agent. [INFERENCE] Defines `brain/msg/Kick` (`/kick_ball`), by its name; the package is outside the sourced workspaces, so the type cannot be decoded. |
| `com_boosterobotics_default` | Orin | `/opt/booster/booster_agent_data/data/agents/extract/com.boosterobotics.default/agent` | node | `pyagent_aarch64`; launch file `launch.py` | [UNKNOWN] | The default Booster agent, runs `/com_boosterobotics_default`. |
| `cv_bridge` | both | `ros2/`, `BoosterRos2/install` | library | none | [UNKNOWN] | Booster's own copy of the standard package, next to the one in `/opt/ros/humble`. [UNKNOWN] Whether they differ. |
| `dance_demo_agent` | Orin | `/opt/booster/booster_agent_data/data/agents/extract/com.boosterobotics.dance_demo/agent` | node | launch file `launch.py` | [UNKNOWN] | Booster's `dance_demo` agent. |
| `detection` | Orin | `BoosterFaceDetection/install` | node and message types | `src/detection/yolo_detection.py` | [UNKNOWN] | [INFERENCE] YOLO object and face detection. Types `Detection`, `DetectionMsgs`, `PersonFace`, `PersonFaceMsgs`. Its service is disabled. |
| `mcap_vendor` | both | `/home/<user>/.bs-server/RosBagRecord/install/install` | library | none | [UNKNOWN] | [INFERENCE] Part of Booster's recorder, with `rosbag2_storage_mcap`; records in the MCAP format. |
| `multi_voice_agent` | Orin | `/opt/booster/booster_agent_data/data/agents/extract/com.boosterobotics.ai_chat/agent` | node | `multi_voice_agent` (executable); launch file `launch.py` | [UNKNOWN] | Booster's `ai_chat` agent. |
| `realsense2_camera` | Orin | `/home/booster/ThirdParty/realsense-ros/install` | node | `realsense2_camera_node`; started by `bin/script/launch/booster_camera.launch.py` | [UNKNOWN] | Head camera driver (third party). |
| `realsense2_camera_msgs` | Orin | `/home/booster/ThirdParty/realsense-ros/install` | message and service types | none | [UNKNOWN] | `Metadata`, `Extrinsics`, service `DeviceInfo`. |
| `realsense2_description` | Orin | `/home/booster/ThirdParty/realsense-ros/install` | [UNKNOWN] | [UNKNOWN] | [UNKNOWN] | [INFERENCE] Camera model files, by its name. |
| `rosbag2_storage_mcap` | both | `/home/<user>/.bs-server/RosBagRecord/install/install` | library | none | [UNKNOWN] | See `mcap_vendor`. |
| `teaching_agent` | Orin | `/opt/booster/booster_agent_data/data/agents/extract/com.boosterobotics.teaching/agent` | node | launch file `launch.py` | [UNKNOWN] | Booster's `teaching` agent. |
| `vision` | Orin | `/opt/booster/booster_agent_data/data/agents/extract/com.boosterobotics.soccer/agent` | node | launch file `launch.py` | [UNKNOWN] | Vision of Booster's `soccer` agent. |

- A package installed in several places: [UNKNOWN] which copy a program loads. It depends on the order of the `setup.bash` files sourced, see [[software_overview#Load the Booster message types]].
- Launch file `bin/script/launch/robot_state_publisher.launch.py` starts the stock `robot_state_publisher` (service disabled). [UNKNOWN] Which URDF it loads.

## Message types

| Type | Fields | Notes |
|---|---|---|
| `booster/msg/MotionState` | [UNKNOWN] | No definition on the robot. |
| `booster_interface/msg/BatteryState` | `float32 voltage`, `current`, `soc`, `average_voltage`, ... | Fields and limits: [[hardware-overview#Power and battery]]. |
| `booster_interface/msg/ButtonEventMsg` | [UNKNOWN] | |
| `booster_interface/msg/FallDownState` | `uint32 fall_down_state`, `bool is_recovery_available` | Constants for `fall_down_state`: `IS_READY=0`, `IS_FALLING=1`, `HAS_FALLEN=2`, `IS_GETTING_UP=3`. |
| `booster_interface/msg/HandDdsMsg` | [UNKNOWN] | Defined, but `/booster_hand` uses `booster_msgs/msg/HandDdsMsg`. |
| `booster_interface/msg/HandReplyData` | [UNKNOWN] | |
| `booster_interface/msg/HandTouchData` | [UNKNOWN] | |
| `booster_interface/msg/ImuState` | `float32[3] rpy`, `gyro`, `acc` | Part of `LowState`. [UNKNOWN] Units. |
| `booster_interface/msg/LightControlMsg` | [UNKNOWN] | |
| `booster_interface/msg/LowCmd` | `int8 cmd_type`, `MotorCmd[] motor_cmd` | Constants for `cmd_type`: `CMD_TYPE_PARALLEL=0`, `CMD_TYPE_SERIAL=1`. |
| `booster_interface/msg/LowState` | `ImuState imu_state`, `MotorState[] motor_state_parallel`, `MotorState[] motor_state_serial` | 23 entries in each array. |
| `booster_interface/msg/MotorCmd` | `int8 mode`, `float32 q`, `dq`, `tau`, `kp`, `kd`, `weight` | Part of `LowCmd`. [UNKNOWN] Meaning of `mode` and `weight`. |
| `booster_interface/msg/MotorState` | `int8 mode`, `float32 q`, `dq`, `ddq`, `tau_est`, `int8 temperature`, `uint32 lost`, `uint32[2] reserve` | Part of `LowState`. Meaning of `temperature` and `reserve`: [[hardware-overview#Motor state]]. |
| `booster_interface/msg/Odometer` | `float32 x`, `y`, `theta` | [INFERENCE] Units m, m and rad. |
| `booster_interface/msg/ProneBodyControlStatus` | [UNKNOWN] | |
| `booster_interface/msg/RawBytesMsg` | [UNKNOWN] | Raw bytes; the content of each topic is Booster's own format. |
| `booster_interface/msg/RemoteControllerState` | [UNKNOWN] | |
| `booster_interface/msg/RobocupBehaviorStatus` | [UNKNOWN] | |
| `booster_interface/msg/RobotProcessStateMsg` | [UNKNOWN] | |
| `booster_interface/msg/RobotReplayTrajID` | [UNKNOWN] | |
| `booster_interface/msg/RobotStatesMsg` | `int32 current_mode`, `int32 current_body_control`, `int32[] current_actions` | Mode numbers: [[rpc_api#Mode numbers]]. |
| `booster_interface/msg/RobotStatusDdsMsg` | [UNKNOWN] | |
| `booster_interface/msg/TrainedTrajStatus` | [UNKNOWN] | |
| `booster_interface/srv/AgentService` | request `string body`, response `string body` | |
| `booster_interface/srv/RpcService` | [UNKNOWN] | See [[rpc_api#Service]]. |
| `booster_msgs/msg/BinaryData` | [UNKNOWN] | |
| `booster_msgs/msg/HandDdsMsg` | [UNKNOWN] | No definition on the robot. |
| `booster_msgs/msg/RpcReqMsg` | `string uuid`, `string header` (JSON text), `string body` | See [[rpc_api#Message format]]. |
| `booster_msgs/msg/RpcRespMsg` | `string uuid`, `string header` (JSON text), `string body` | See [[rpc_api#Message format]]. |
| `brain/msg/Kick` | [UNKNOWN] | No definition on the robot (package `brain` not found). |
| `detection/msg/Detection`, `DetectionMsgs`, `PersonFace`, `PersonFaceMsgs` | [UNKNOWN] | Defined; no topic uses them. |

Where the definitions are:

- Four workspaces under `/opt/booster/*/install` on the Orin hold Booster's definitions: `BoosterRos2`, `BoosterRos2Interface`, `BoosterAgent`, `BoosterFaceDetection`.
- `booster_interface` holds 36 messages and the services `AgentService` and `RpcService`.
- [UNKNOWN] Whether the definitions can be built off the robot, for example on a laptop.

Topics per message package:

| Package | Topics |
|---|---|
| `booster` | 1 |
| `booster_interface` | 21 |
| `booster_msgs` | 89 |
| `brain` | 1 |
| `geometry_msgs` | 2 |
| `nav_msgs` | 1 |
| `rcl_interfaces` | 2 |
| `realsense2_camera_msgs` | 3 |
| `sensor_msgs` | 18 |
| `std_msgs` | 1 |
| `tf2_msgs` | 2 |
| `theora_image_transport` | 3 |

## Frames

| Frame | Parent | Published by | Description |
|---|---|---|---|
| `aahead_pitch_link` | [UNKNOWN] | [UNKNOWN] | Head pitch link; parent of the head camera frames in `/tf`. |
| `base_link` | not present | | Not on COSMO. [INFERENCE] `trunk` takes its place: it is the child frame of `/odom` and the frame of `/imu/data`. |
| `head_camera_frame` | [UNKNOWN] | [UNKNOWN] | Base frame of the camera driver (`base_frame_id`). [UNKNOWN] Whether it appears in `/tf` or `/tf_static`. |
| `head_color_optical_frame` | `aahead_pitch_link` | `/tf` | Frame of both head `camera_info` topics. |
| `head_point` | `aahead_pitch_link` | `/tf` | [UNKNOWN] What it marks. |
| `map` | [UNKNOWN] | [UNKNOWN] | Not seen. |
| `odom` | [UNKNOWN] | `/odom` message | `frame_id` of `/odom`. [UNKNOWN] Whether `odom` to `trunk` is also sent on `/tf`. |
| `trunk` | `odom` (in `/odom`) | `/odom` message | Torso. Frame of `/imu/data`. |

- `/tf` holds only head frames. No whole-body frame tree is published: Booster's `robot_state_publisher` service is disabled. [INFERENCE] A whole-body tree needs `/joint_states`, the odometry and the URDF.
- [UNKNOWN] Content of `/tf_static`.

## Known problems

| Symptom | Cause | Fix |
|---|---|---|
| `/booster_video_stream` shows nothing | No publisher: Booster's video-stream service is disabled | Use `/boostercamera/head/rgb` |
| The `compressed` topics under `/boostercamera/camera/` show no image [UNVERIFIED] | [INFERENCE] The driver publishes its images under other names | Use `/boostercamera/head/rgb` or `/boostercamera/head/depth` |
| A topic cannot be decoded | Its type has no definition on the robot, see [Message types](#message-types) | None |
| Topic and node lists differ between runs | With `--no-daemon`, the discovery time is too short | Add `--spin-time 10` |
| `/battery_state` sends no messages | COSMO is on mains power. [UNKNOWN] Whether messages arrive on battery | None |

Problems with the Foxglove bridge: [[software_overview#Known problems]].
