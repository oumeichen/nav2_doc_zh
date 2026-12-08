# First-Time Robot Setup Guide（首次机器人配置指南）

> 原文：[First-Time Robot Setup Guide](https://docs.nav2.org/setup_guides/index.html)

本节汇集一组指南，帮助读者正确配置 Nav2。目标包括：

- 帮助新用户在新机器人上配置 Navigation2
- 帮助使用自制机器人的读者，正确将其接入 ROS / Navigation2
- 作为更有经验读者的检查清单、模板或样板参考
- 提供可在 Gazebo、RViz 等仿真器/工具上运行的示例，即使没有实体机器人也能学习 Nav2 配置流程
- 给出配置相关软件包、以及整合机器人平台各组件（传感器、里程计等）的要点与技巧

首次配置机器人时，我们将覆盖以下主题：

- 介绍 TF2，并配置机器人的 URDF 与 SDF
- 配置用于机器人里程计（odometry）的传感器源
- 配置用于感知（perception）的传感器源
- 为机器人配置圆形或任意形状的足迹（footprint）
- 选择并配置规划器 / 控制器等导航插件
- 使用生命周期节点（Lifecycle）管理，便于拉起相关传感器或其他节点

下方分别提供 **Gazebo Classic** 与 **Gazebo（现代版）** 的教程。Gazebo Classic 用于 ROS 2 Humble 及更早发行版；Gazebo（Gazebo Harmonic 或更新）用于 ROS 2 Jazzy 及更新发行版。

请根据你的 ROS 2 发行版选择对应指南：

## Setup Guide for Gazebo（现代 Gazebo，Jazzy+）

1. [Setup Guide for Gazebo](01_gazebo.md)
2. [Setting Up Transformations](03_transformation/01_setup_transforms.md)
3. [Setting Up The URDF](04_urdf/01_setup_urdf.md)
4. [Setting Up The SDF - Gazebo](05_sdf/01_setup_sdf.md)
5. [Setting Up Odometry - Gazebo](06_odom/01_setup_odom_gz.md)
6. [Smoothing Odometry using Robot Localization](06_odom/03_setup_robot_localization.md)
7. [Setting Up Sensors - Gazebo](07_sensors/01_setup_sensors_gz.md)
8. [Mapping and Localization](07_sensors/03_mapping_localization.md)
9. [Setting Up the Robot’s Footprint](08_footprint/01_setup_footprint.md)
10. [Setting Up Navigation Plugins](09_algorithm/01_select_algorithm.md)

## Setup Guide for Gazebo Classic（Humble 及更早）

1. [Setup Guide for Gazebo Classic](02_gazebo_classic.md)
2. [Setting Up Transformations](03_transformation/01_setup_transforms.md)
3. [Setting Up The URDF](04_urdf/01_setup_urdf.md)
4. [Setting Up Odometry - Gazebo Classic](06_odom/02_setup_odom_gz_classic.md)
5. [Smoothing Odometry using Robot Localization](06_odom/03_setup_robot_localization.md)
6. [Setting Up Sensors - Gazebo Classic](07_sensors/02_setup_sensors_gz_classic.md)
7. [Mapping and Localization](07_sensors/03_mapping_localization.md)
8. [Setting Up the Robot’s Footprint](08_footprint/01_setup_footprint.md)
9. [Setting Up Navigation Plugins](09_algorithm/01_select_algorithm.md)

---

返回 [仓库首页](../../README.md)
