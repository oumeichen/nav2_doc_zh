# 使用 Rotation Shim Controller

> 原文：[Using Rotation Shim Controller](https://docs.nav2.org/tutorials/docs/using_shim_controller.html)  
> 所属：[General Tutorials](../index.md)

- [概述](#overview)
- [什么是 Rotation Shim Controller？](#what-is-the-rotation-shim-controller)
- [配置 Rotation Shim Controller](#configuring-rotation-shim-controller)
- [配置主控制器](#configuring-primary-controller)
- [演示运行](#demo-execution)

## 概述 {#overview}

本教程介绍如何为机器人配置 `RotationShimController`，以便在开始跟踪路径时实现直观的原地旋转行为。本教程的目标是说明该控制器的价值、如何配置它、如何配置与之配合的主控制器，以及一个使用示例。

开始本教程前，强烈建议先完成 [Getting Started](../../getting-started/index.md)，尤其是若你刚接触 ROS 与 Nav2。要求是安装包含本包的最新 Nav2 / ROS 2。

## 什么是 Rotation Shim Controller？ {#what-is-the-rotation-shim-controller}

该控制器因 TEB 和 DWB 的特性而开发，但适用于任何希望实现原地旋转行为的主控制器插件类型。`TEB` 在小转弯或路径起始朝向与当前朝向差异很大时，往往会以 somewhat surprising 的方式快速甩动机器人，这是弹性带方法的特性。`DWB` 可以调参实现各种行为，但将其调为优秀路径跟踪器时，往往不太擅长处理与当前朝向相差较远的全新路径——总存在权衡。让 TEB 和 DWB 在更好的起点上开始跟踪路径，能显著简化控制器调参，并为旁观者带来更直观的结果。

请注意，并非必须使用此控制器。许多用户在不使用它的情况下也能成功，但若机器人在开始路径跟踪任务（或其他任务）前可能需要原地旋转，使用它会很有优势。

`nav2_rotation_shim_controller` 会检查机器人与 newly received path 之间的大致朝向差。若在阈值内，将把请求传递给 `primary_controller` 执行任务。若超出阈值，该控制器将使机器人原地旋转至路径朝向。一旦进入容差范围，控制权将从 rotation shim controller 移交给主控制器插件。此时，机器人的主插件将接管，实现向任务的平滑交接。

`RotationShimController` 最适合：

- 可以原地旋转的机器人，如差速和全向机器人。
- 在开始跟踪与当前朝向显著不同的新路径时，偏好原地旋转——或当为任务调参时 tight rotations 较困难。
- 使用非运动学可行规划器，如 NavFn、Theta* 或 Smac 2D（可行规划器如 Smac Hybrid-A* 和 State Lattice 会从机器人实际起始朝向开始搜索，无需旋转，因为其路径保证满足物理约束）。

> **注意**
>
> Regulated Pure Pursuit 已内置此功能，因此无需与 RPP 配合使用。但它适用于所有其他控制器。完整控制器插件列表见 [Navigation Plugins](https://docs.nav2.org/plugins/index.html#plugins)。

## 配置 Rotation Shim Controller {#configuring-rotation-shim-controller}

该控制器是一个 shim，因为它位于主控制器插件与 controller server 之间。它接收命令并预处理以旋转至目标朝向，满足条件后将执行控制移交给主插件——充当简单的透传。

因此，其配置与其他插件非常相似。下方代码块中，我们已将 `RotationShimController` 添加为 controller server 中的路径跟踪插件。下方还配置了其内部参数，从 `angular_dist_threshold` 到 `max_angular_accel`。

```
controller_server:
  ros__parameters:
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    progress_checker_plugins: ["progress_checker"] # progress_checker_plugin: "progress_checker" For Humble and older
    goal_checker_plugins: ["goal_checker"]
    controller_plugins: ["FollowPath"]
    progress_checker:
      plugin: "nav2_controller::SimpleProgressChecker"
      required_movement_radius: 0.5
      movement_time_allowance: 10.0
    goal_checker:
      plugin: "nav2_controller::SimpleGoalChecker"
      xy_goal_tolerance: 0.25
      yaw_goal_tolerance: 0.25
      stateful: True
    FollowPath:
      plugin: "nav2_rotation_shim_controller::RotationShimController"
      angular_dist_threshold: 0.785
      forward_sampling_distance: 0.5
      rotate_to_heading_angular_vel: 1.8
      max_angular_accel: 3.2
      max_cost_threshold: 254.0
      simulate_ahead_time: 1.0

```

Rotation Shim Controller 非常简单，只有少量参数用于决定触发条件：

- `angular_dist_threshold`：机器人当前朝向与近似路径起始朝向之间的角度差（弧度），超过此值将触发旋转行为。机器人进入此阈值后，控制权移交给主控制器插件。
- `forward_sampling_distance`：沿路径选取点的距离（米），用于近似路径起始朝向。类似于「lookahead」点。
- `rotate_to_heading_angular_vel`：触发行为时，机器人旋转至目标朝向的角速度（rad/s）。
- `max_angular_accel`：触发行为时，机器人旋转至目标朝向的角加速度（rad/s²）。
- `max_cost_threshold`：检测碰撞的最大 footprint 代价阈值。默认 254.0，即 LETHAL_OBSTACLE。
- `simulate_ahead_time`：前向投影旋转命令以检查碰撞的时间（秒）。

## 配置主控制器 {#configuring-primary-controller}

`RotationShimController` 还有一个未在上述提及的参数：`primary_controller`。这是应用希望用作主要工作模式的主控制器类型。下方示例将主控制器设为 `DWB`（为简洁起见，已移除 progress 和 goal checker）。

```
controller_server:
  ros__parameters:
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "nav2_rotation_shim_controller::RotationShimController"
      angular_dist_threshold: 0.785
      forward_sampling_distance: 0.5
      rotate_to_heading_angular_vel: 1.8
      max_angular_accel: 3.2
      max_cost_threshold: 254.0
      simulate_ahead_time: 1.0
      primary_controller:
        plugin: "dwb_core::DWBLocalPlanner"
        # DWB parameters
        ...
        ...
        ...

```

## 演示运行 {#demo-execution}

[▶ 观看视频](https://www.youtube.com/watch?v=t-g2CBGByEw)
