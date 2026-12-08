# 配置 Velocity Smoother（Configuring Velocity Smoother）

> 原文：[Configuring Velocity Smoother](https://docs.nav2.org/configuration/packages/configuring-velocity-smoother.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_velocity_smoother)。

`nav2_velocity_smoother` 是一个包含 lifecycle 组件节点的包，用于平滑 Nav2 发送给机器人控制器的速度。该包旨在实现 Nav2 到机器人硬件的速度、加速度与死区平滑，以平滑某些局部轨迹 planner 控制输出可能存在的加速度/抖动运动，减少机器人电机与硬件控制器的磨损。它还可以以高于 controller server 发布速率的频率插值速度命令。

更多信息见该包的 README。

## Velocity Smoother 参数（Velocity Smoother Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `use_realtime_priority` | bool | false | 为 controller server 添加软实时优先级，以更好地保证时间敏感代码段的资源。这会将 controller 执行线程优先级设为高于系统其余部分（`90`），以满足调度 deadline，减少 loop rate 丢失。要使用此功能，需在 `/etc/security/limits.conf` 中设置以下内容，以授予用户空间访问提升优先级权限：`<username> soft rtprio 99`、`<username> hard rtprio 99` |
| `smoothing_frequency` | double | 20.0 | 使用最后接收的速度命令进行速度、加速度与死区约束平滑的频率（Hz）。若约等于局部轨迹 planner 的速率，应通过加速度约束平滑速度命令。若设置更高，将插值并向硬件控制器提供平滑命令集。 |
| `scale_velocities` | bool | false | 是否按比例调整速度的其他分量，以匹配因加速度限制某分量所需的变化。这将尝试调整所有分量以沿相同方向运动，但仍强制加速度限制以保证合规，即使这意味着略微偏离命令轨迹。 |
| `feedback` | string | "OPEN_LOOP" | 用于获取机器人当前速度状态的反馈类型。`OPEN_LOOP` 模式下，使用最后命令的速度作为下一迭代的当前速度。当加速度限制设置适当时，这是合理假设。`CLOSED_LOOP` 模式下，使用 `odom` 话题的里程计估计机器人当前速度。闭环模式下，里程计相对于平滑频率应具有高频率和低延迟。 |
| `max_velocity` | vector\<double\> | [0.5, 0.0, 2.5] | `[x, y, theta]` 轴或完整 6-DoF 的 `[x, y, z, roll, pitch, yaw]` 最大速度（m/s）。 |
| `min_velocity` | vector\<double\> | [-0.5, 0.0, -2.5] | `[x, y, theta]` 轴或完整 6-DoF 的 `[x, y, z, roll, pitch, yaw]` 最小速度（m/s）。带符号，因此倒车必须为负。注意：旋转速度负方向为右手转向，因此无论是否偏好倒车，该值应始终为负。 |
| `deadband_velocity` | vector\<double\> | [0.0, 0.0, 0.0] | 发送给机器人硬件控制器的 `[x, y, theta]` 轴或完整 6-DoF 的 `[x, y, z, roll, pitch, yaw]` 最小速度（m/s），以防止因该速度因失速扭矩无法达到而损坏硬件控制器的小命令。 |
| `velocity_timeout` | double | 1.0 | 超时（秒），超过后 velocity smoother 将发送清零的 `Twist` 命令并停止发布。 |
| `max_accel` | vector\<double\> | [2.5, 0.0, 3.2] | 各轴 `[x, y, theta]` 或完整 6-DoF 的 `[x, y, z, roll, pitch, yaw]` 最大加速度。 |
| `max_decel` | vector\<double\> | [-2.5, 0.0, -3.2] | 各轴 `[x, y, theta]` 或完整 6-DoF 的 `[x, y, z, roll, pitch, yaw]` 最小加速度。带符号，因此通常应全部为负。 |
| `odom_topic` | string | "odom" | 在 `CLOSED_LOOP` 运行模式下查找机器人里程计的话题。 |
| `odom_duration` | double | 0.1 | 在 `CLOSED_LOOP` 运行模式下，缓冲里程计命令以估计机器人速度的时间（秒）。 |
| `enable_stamped_cmd_vel` | bool | true | 是否使用 `geometry_msgs::msg::Twist` 或 `geometry_msgs::msg::TwistStamped` 速度数据。true 使用 TwistStamped，false 使用 Twist。 |

> **注意**
>
> 该参数在 Jazzy 及更早版本中默认为 `false`！Kilted 及更新版本默认使用 `TwistStamped`。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `stamp_smoothed_velocity_with_smoothing_time` | bool | false | 是否在接收最后一条命令速度后，对平滑后的 `geometry_msgs:msg::TwistStamped` cmd_vel 消息时间戳进行插值。仅在 Jazzy 中作为 Lyrical 及更新版本现已默认行为的 backport 提供。默认为 `false` 以保持向后兼容。 |
| `bond_heartbeat_period` | double | 0.25 | lifecycle node bond 机制的发布周期（/bond 话题）。若小于等于 0.0 则禁用。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

## 示例（Example）

```
velocity_smoother:
  ros__parameters:
    smoothing_frequency: 20.0
    scale_velocities: false
    feedback: "OPEN_LOOP"
    max_velocity: [0.5, 0.0, 2.5]
    min_velocity: [-0.5, 0.0, -2.5]
    deadband_velocity: [0.0, 0.0, 0.0]
    velocity_timeout: 1.0
    max_accel: [2.5, 0.0, 3.2]
    max_decel: [-2.5, 0.0, -3.2]
    odom_topic: "odom"
    odom_duration: 0.1
    use_realtime_priority: false
    enable_stamped_cmd_vel: false
    stamp_smoothed_velocity_with_smoothing_time: false  # ONLY IN JAZZY

```

---

返回 [Configuration Guide](../index.md)
