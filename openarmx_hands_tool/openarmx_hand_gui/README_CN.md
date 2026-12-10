# openarmx_hand_gui 使用说明

[English](README.md) | 中文

## 构建

```bash
cd /home/openarmx/openarmx_hands
colcon build --symlink-install --packages-select openarmx_hand_gui
source install/setup.bash
```

## O6 手动控制 GUI

先启动 O6 仿真或真机 bringup，再启动 GUI：

```bash
ros2 run openarmx_hand_gui o6_manual_control_gui
```

GUI 发布：

```text
/openarmx/o6/left/command
/openarmx/o6/right/command
/openarmx/o6/left/setting_cmd
/openarmx/o6/right/setting_cmd
```

## 版本

**当前版本**：0.0.0

## 致谢

本包是 OpenArmX 机器人平台生态系统的一部分，专为协作机器人领域的研究和工业应用而开发。

---

## 📞 联系我们

### FOXTECH

| 联系方式 | 信息 |
|---------|------|
| 📧 邮箱 | support1@foxtechrobot.com |
| 📱 电话 / WhatsApp | +86 186 9812 6104 |
| 📍 地址 | 天津市西青区・国家级自主创新示范区（华苑科技园） |
| 👤 联系人 | 张女士 |
