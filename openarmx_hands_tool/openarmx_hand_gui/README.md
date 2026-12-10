# openarmx_hand_gui User Guide

English | [中文](README_CN.md)

## Build

```bash
cd /home/openarmx/openarmx_hands
colcon build --symlink-install --packages-select openarmx_hand_gui
source install/setup.bash
```

## O6 Manual Control GUI

Start the O6 simulation or real-robot bringup first, then launch the GUI:

```bash
ros2 run openarmx_hand_gui o6_manual_control_gui
```

The GUI publishes to:

```text
/openarmx/o6/left/command
/openarmx/o6/right/command
/openarmx/o6/left/setting_cmd
/openarmx/o6/right/setting_cmd
```

## Version

**Current Version**: 0.0.0

## Acknowledgements

This package is part of the OpenArmX robotics ecosystem, developed for research and industrial applications in collaborative robotics.

---

## 📞 Contact Us
### FOXTECH
| Contact | Information |
|---------|------|
| 📧 Email | support1@foxtechrobot.com |
| 📱 Phone / WhatsApp | +86 186 9812 6104 |
| 📍 Address | No.1 Plant, HIGHLAND Industrial Park, No.35 Cai Zhi Road, Xuefu Industrial Zone, Xiqing District, Tianjin,China. |
| 👤 Contact Person | Anni Zhang |
