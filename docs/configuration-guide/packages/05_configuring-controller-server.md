# 配置 Controller Server（Configuring Controller Server）

> 原文：[Configuring Controller Server](https://docs.nav2.org/configuration/packages/configuring-controller-server.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_controller)。

Controller Server 实现了处理栈中控制器请求的服务器，并托管插件实现的映射。它将接收路径以及要使用的 controller、progress checker 与 goal checker 插件名称，并调用相应插件。它还托管局部 costmap。

## 参数（Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `controller_frequency` | double | 20.0 | 运行控制器的频率（Hz）。 |
| `costmap_update_timeout` | double | 0.3 | 在计算控制输出之前等待 costmap 完全更新的超时（秒）。 |
| `use_realtime_priority` | bool | false | 为 controller server 添加软实时优先级，以更好地保证时间敏感代码段的资源。这会将 controller 的执行线程优先级设为高于系统其余部分（`90`），以满足调度 deadline，减少 loop rate 丢失。要使用此功能，需在 `/etc/security/limits.conf` 中设置以下内容，以授予用户空间提升优先级权限：`<username> soft rtprio 99`、`<username> hard rtprio 99` |
| `publish_zero_velocity` | bool | true | 目标退出时是否发布零速度命令。这对目标终止时停止机器人很有用。 |
| `controller_plugins` | vector\<string\> | ['FollowPath'] | 用于处理请求与参数的 controller 插件映射名称列表。 |
| `progress_checker_plugins` | vector\<string\> | ["progress_checker"] | 用于检查机器人前进情况的 progress checker 插件映射名称。Humble 及更早版本为单个字符串插件 `progress_checker_plugin`。 |
| `goal_checker_plugins` | vector\<string\> | ["goal_checker"] | 用于检查是否到达目标的 goal checker 插件映射名称。当插件数量超过 2 个时，每个 `FollowPath` action 需通过其 `goal_checker_id` 字段指定 goal checker 插件名称。 |
| `path_handler_plugins` | vector\<string\> | ["PathHandler"] | 用于处理规划器路径的 path handler 插件映射名称。当插件数量超过 2 个时，每个 `FollowPath` action 需通过其 `path_handler_id` 字段指定 path handler 插件名称。 |
| `min_x_velocity_threshold` | double | 0.0001 | controller server 在将里程计消息发送给 controller 插件之前会过滤其中的速度部分。低于此阈值（m/s）的里程计值将被设为 0.0。 |
| `min_y_velocity_threshold` | double | 0.0001 | controller server 在将里程计消息发送给 controller 插件之前会过滤其中的速度部分。低于此阈值（m/s）的里程计值将被设为 0.0。对于非全向机器人。 |
| `min_theta_velocity_threshold` | double | 0.0001 | controller server 在将里程计消息发送给 controller 插件之前会过滤其中的速度部分。低于此阈值（rad/s）的里程计值将被设为 0.0。 |
| `failure_tolerance` | double | 0.0 | 被调用的 controller 插件可失败（即插件的 `computeVelocityCommands` 函数抛出异常）的最长持续时间（秒），超过后 `nav2_msgs::action::FollowPath` action 失败。设为特殊值 -1.0 表示无限，0 表示禁用，任意正值表示相应超时。 |
| `speed_limit_topic` | string | "speed_limit" | 订阅的速度限制话题名称。可由 Speed Filter 发布（请参阅 [Speed Filter Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/speed_filter.html#speed-filter) 配置页）。若不使用 Speed Filter，也可由外部 server 发布[这些消息](https://github.com/ros-navigation/navigation2/blob/main/nav2_msgs/msg/SpeedLimit.msg)。 |
| `odom_topic` | string | "odom" | 获取瞬时速度测量值的话题。 |
| `odom_duration` | double | 0.3 | 缓冲里程计命令以估计机器人速度的时间（秒）。 |
| `enable_stamped_cmd_vel` | bool | true | 是否使用 `geometry_msgs::msg::Twist` 或 `geometry_msgs::msg::TwistStamped` 速度数据。true 使用 TwistStamped，false 使用 Twist。 |
| `bond_heartbeat_period` | double | 0.25 | lifecycle node bond 机制的发布周期（/bond 话题）。若小于等于 0.0 则禁用。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |
| `search_window` | double | 2.0 | 搜索算法沿路径查找最近点的距离（米）。 |

> **注意**
>
> `enable_stamped_cmd_vel` 在 Jazzy 及更早版本中默认为 `false`！Kilted 及更新版本默认使用 `TwistStamped`。

> **注意**
>
> `controller_plugins` 列表中定义的每个插件命名空间都需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的插件类型。

`controller_plugins` 示例：

```
controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"

```

> **注意**
>
> 定义的插件命名空间需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的插件类型。

`progress_checker_plugins` 示例：

```
controller_server:
  ros__parameters:
    progress_checker_plugins: ["progress_checker"] # progress_checker_plugin: "progress_checker" For Humble and older
    progress_checker:
      plugin: "nav2_controller::SimpleProgressChecker"

```

> **注意**
>
> 定义的插件命名空间需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的插件类型。

`goal_checker_plugins` 示例：

```
controller_server:
  ros__parameters:
    goal_checker_plugins: ["goal_checker"]
    goal_checker:
      plugin: "nav2_controller::SimpleGoalChecker"

```

> **注意**
>
> 定义的插件命名空间需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的插件类型。

`path_handler_plugins` 示例：

```
controller_server:
  ros__parameters:
    path_handler_plugins: ["PathHandler"]
    path_handler:
      plugin: "nav2_controller::FeasiblePathHandler"

```

## 提供的插件（Provided Plugins）

以下插件位于 `nav2_controller` 命名空间内。

- [SimpleProgressChecker](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/simple_progress_checker.html)
- [PoseProgressChecker](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/pose_progress_checker.html)
- [AxisGoalChecker](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/axis_goal_checker.html)
- [AdaptiveToleranceGoalChecker](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/adaptive_tolerance_goal_checker.html)
- [SimpleGoalChecker](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/simple_goal_checker.html)
- [StoppedGoalChecker](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/stopped_goal_checker.html)
- [PositionGoalChecker](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/position_goal_checker.html)
- [FeasiblePathHandler](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/feasible_path_handler.html)

## 默认插件（Default Plugins）

当未覆盖 `progress_checker_plugins`、`goal_checker_plugin`、`path_handler_plugin` 或 `controller_plugins` 参数时，将加载以下默认插件：

| 命名空间 | 插件 |
| --- | --- |
| "progress_checker" | "nav2_controller::SimpleProgressChecker" |
| "goal_checker" | "nav2_controller::SimpleGoalChecker" |
| "path_handler" | "nav2_controller::FeasiblePathHandler" |
| "FollowPath" | "dwb_core::DWBLocalPlanner" |

## 示例（Example）

```
controller_server:
  ros__parameters:
    controller_frequency: 20.0
    costmap_update_timeout: 0.3
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    failure_tolerance: 0.3
    odom_topic: "odom"
    odom_duration: 0.3
    progress_checker_plugins: ["progress_checker"] # progress_checker_plugin: "progress_checker" For Humble and older
    goal_checker_plugins: ["goal_checker"] # goal_checker_plugin: "goal_checker" For Galactic and older
    path_handler_plguins: ["PathHandler"]
    controller_plugins: ["FollowPath"]
    progress_checker:
      plugin: "nav2_controller::SimpleProgressChecker"
      required_movement_radius: 0.5
      movement_time_allowance: 10.0
    goal_checker:
      plugin: "nav2_controller::SimpleGoalChecker"
      xy_goal_tolerance: 0.25
      yaw_goal_tolerance: 0.25
      path_length_tolerance: 1.0
      stateful: True
    PathHandler:
      plugin: "nav2_controller::FeasiblePathHandler"
      prune_distance: 2.0
      enforce_path_inversion: True
      enforce_path_rotation: False
      inversion_xy_tolerance: 0.2
      inversion_yaw_tolerance: 0.4
      minimum_rotation_angle: 0.785
      reject_unit_path: False
    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"

```

---

返回 [Configuration Guide](../index.md)
