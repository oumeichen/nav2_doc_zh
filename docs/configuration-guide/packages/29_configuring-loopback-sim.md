# Loopback Simulator（回环仿真器）

> 原文：[Loopback Simulator](https://docs.nav2.org/configuration/packages/configuring-loopback-sim.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_loopback_sim)。

`nav2_loopback_sim` 是一个独立仿真器，用于创建非物理仿真的“回环”，以替代机器人硬件和物理仿真器（Gazebo、Bullet、Isaac Sim 等）。它根据 command velocity 的输出请求计算机器人里程计，创建完美的“无摩擦平面”式仿真，适用于单元测试、系统测试、高层系统研发、在不考虑定位精度或系统动力学的情况下测试行为，以及多机器人仿真。

## 参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `update_duration` | double | 0.01 | 更新间隔（s）。 |
| `base_frame_id` | string | `"base_link"` | 使用的基座坐标系。 |
| `odom_frame_id` | string | `"odom"` | 使用的里程计坐标系。 |
| `map_frame_id` | string | `"map"` | 使用的地图坐标系。 |
| `scan_frame_id` | string | `"base_scan"` | 发布扫描时使用的扫描坐标系。 |
| `enable_stamped_cmd_vel` | bool | True | `cmd_vel` 是否带时间戳（即 Twist 或 TwistStamped）。<br>**注意：** Jazzy 及更早版本该参数默认为 `false`！Kilted 及更新版本默认使用 `TwistStamped`。 |
| `scan_publish_dur` | double | 0.1 | 发布扫描的间隔（s）。 |
| `odom_publish_dur` | double | \<update_duration\> | 发布里程计的间隔（s）。默认为 `update_duration`。 |
| `publish_map_odom_tf` | bool | true | 是否发布从 `map_frame_id` 到 `odom_frame_id` 的 tf。 |
| `publish_scan` | bool | true | 是否发布模拟激光扫描。 |
| `publish_clock` | bool | true | 是否向 `/clock` 发布仿真时钟。 |
| `speed_factor` | double | 1.0 | 仿真时钟的速度因子，如 `2.0` 表示以 2 倍墙钟时间运行仿真。仅在 `publish_clock` 为 `true` 时使用，可动态重配置。 |
| `scan_range_min` | double | 0.05 | 扫描的最小可测距离（m）。低于该值的读数视为无效。 |
| `scan_range_max` | double | 30.0 | 扫描的最大可测距离（m）。超出该值的读数视为超量程。 |
| `scan_angle_min` | double | -3.14 | 扫描起始角（rad）（最左角）。 |
| `scan_angle_max` | double | 3.14 | 扫描结束角（rad）（最右角）。 |
| `scan_angle_increment` | double | 0.0261 | 扫描角分辨率（rad）（相邻测量之间的角度）。 |
| `scan_use_inf` | bool | true | 是否对超量程值使用 `inf`。若为 `false`，值设为 `scan_range_max - 0.1`。 |
| `scan_noise_std` | double | 0.01 | 添加到扫描距离的高斯噪声标准差（m）。 |

## 示例

```
loopback_simulator:
  ros__parameters:
    base_frame_id: "base_footprint"
    odom_frame_id: "odom"
    map_frame_id: "map"
    scan_frame_id: "base_scan"  # tb4_loopback_simulator.launch.py remaps to 'rplidar_link'
    update_duration: 0.02
    publish_scan: true
    publish_clock: true
    speed_factor: 1.0
    scan_range_min: 0.05
    scan_range_max: 30.0
    scan_angle_min: -3.1415
    scan_angle_max: 3.1415
    scan_angle_increment: 0.02617
    scan_use_inf: true
    scan_noise_std: 0.01

```
