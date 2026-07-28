# Dual-Arm Dexterous Hand Usage Tutorial
**English** | [中文](README_CN.md)

## Terminal 1

### Start Shared-Bus Hardware (Default)

```bash
cd ~/openarmx_ws
source install/setup.bash
ros2 launch openarmx_hand_bringup openarmx.bimanual.o6.launch.py \
  control_mode:=mit \
  robot_controller:=forward_position_controller \
  use_fake_hardware:=false \
  o6_hardware_mode:=shared_bus \
  enable_forward_effort:=true
```

### Start Independent O6 Hardware

```bash
ros2 launch openarmx_hand_bringup openarmx.bimanual.o6.launch.py \
  o6_hardware_mode:=independent \
  right_o6_can_interface:=can2 \
  left_o6_can_interface:=can3 \
  control_mode:=mit \
  robot_controller:=forward_position_controller
```

### Simulation

```bash
ros2 launch openarmx_hand_bringup openarmx.bimanual.o6.launch.py \
  o6_hardware_mode:=shared_bus \
  control_mode:=mit \
  robot_controller:=forward_position_controller \
  use_fake_hardware:=true
```

## Terminal 2

### Start the Pico Bridge

```bash
cd ~/openarmx_ws
source install/setup.bash
ros2 run openarmx_teleop_bridge_vr openarmx_teleop_bridge_vr_node
```

## Terminal 3

### Start IK Solving

```bash
cd ~/openarmx_ws
source install/setup.bash
ros2 launch openarmx_teleop_vr teleop_vr.launch.py controller_pose_mode:="hand"
```

## Terminal 4

### Start HIGVR Glove Input

```bash
cd ~/openarmx_ws
source install/setup.bash
ros2 launch openarmx_hands_hig higvr_both.launch.py
```

## 🧪 Inspect Data

```bash
ros2 topic echo /higvr/left_hand
ros2 topic echo /higvr/right_hand
ros2 topic echo /higvr/hand_frame
```

## Terminal 5

### HIGVR-to-O6 Bridge

```bash
cd ~/openarmx_ws
source install/setup.bash
ros2 launch openarmx_hands_bridge higvr_to_o6.launch.py hand:=both
```

See [`src/openarmx_hand_control/README.md`](src/openarmx_hand_control/README.md) for the complete HIGVR-to-O6 control flow and troubleshooting guide.

---

## Author

- **OpenArmX Team**
- Company: Chengdu Changshu Robotics Co., Ltd.
- Website: <https://openarmx.com/>

## Version

v0.1.0

## License

This work is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0).

Copyright (c) 2026 Chengdu Changshu Robotics Co., Ltd.

For more details, see the [LICENSE](LICENSE) file or visit: <http://creativecommons.org/licenses/by-nc-sa/4.0/>

---

## Contact Us

### Chengdu Changshu Robotics Co., Ltd.

| Contact | Information |
|---------|-------------|
| Email | [openarmrobot@gmail.com](mailto:openarmrobot@gmail.com) |
| Phone / WeChat | +86-17746530375 |
| Website | <https://openarmx.com/> |
| Address | Huacheng Machinery Plant, No. 11 Xinye 8th Street, West Area, Tianjin Economic-Technological Development Area |
| Contact Person | Mr. Wang |
