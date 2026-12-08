# 配置 Behavior Server（Configuring Behavior Server）

> 原文：[Configuring Behavior Server](https://docs.nav2.org/configuration/packages/configuring-behavior-server.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_behaviors)。

Behavior Server 实现了处理各类行为（如恢复动作与 docking）请求的服务器，并托管一组实现各种 C++ 行为的插件。也可以为每种自定义行为实现独立的行为服务器，但该服务器允许多种行为共享 costmap、TF buffer 等资源，以降低新增行为的增量成本。

> **注意**
>
> wait 恢复行为没有参数，等待时长由 action 请求指定。
>
> 在 Rolling/Humble 之前，该服务器称为 Recovery server，而非 behavior server。启动文件、行为与测试均已重命名。

## Behavior Server 参数（Behavior Server Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `local_costmap_topic` | string | "local_costmap/costmap_raw" | 用于在局部 costmap 上进行碰撞检测的原始 costmap 话题。 |
| `global_costmap_topic` | string | "global_costmap/costmap_raw" | 用于在全局 costmap 上进行碰撞检测的原始 costmap 话题。 |
| `local_footprint_topic` | string | "local_costmap/published_footprint" | 局部 costmap 坐标系中的 footprint 话题。 |
| `global_footprint_topic` | string | "global_costmap/published_footprint" | 全局 costmap 坐标系中的 footprint 话题。 |
| `cycle_frequency` | double | 10.0 | 运行行为插件的频率。 |
| `transform_tolerance` | double | 0.1 | TF 变换容差。 |
| `local_frame` | string | "odom" | 局部参考坐标系。 |
| `global_frame` | string | "map" | 全局参考坐标系。 |
| `robot_base_frame` | string | "base_link" | 机器人基座坐标系。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `behavior_plugins` | vector\<string\> | {"spin", "back_up", "drive_on_heading", "wait"} | 要使用的插件名称列表，也与 action server 名称对应。 |

> **注意**
>
> 此列表中定义的每个插件命名空间都需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的插件类型。

示例：

```
behavior_server:
  ros__parameters:
    behavior_plugins: ["spin", "backup", "drive_on_heading", "wait"]
    spin:
      plugin: "nav2_behaviors::Spin" # In Iron and older versions, "/" was used instead of "::"
    backup:
      plugin: "nav2_behaviors::BackUp" # In Iron and older versions, "/" was used instead of "::"
    drive_on_heading:
      plugin: "nav2_behaviors::DriveOnHeading" # In Iron and older versions, "/" was used instead of "::"
    wait:
      plugin: "nav2_behaviors::Wait" # In Iron and older versions, "/" was used instead of "::"

```

## 默认插件（Default Plugins）

> **注意**
>
> 在 Iron 及更早版本中，使用 "/" 而非 "::"。

当未覆盖 `behavior_plugins` 参数时，将加载以下默认插件：

| 命名空间 | 插件 |
| --- | --- |
| "spin" | "nav2_behaviors::Spin" |
| "backup" | "nav2_behaviors::BackUp" |
| "drive_on_heading" | "nav2_behaviors::DriveOnHeading" |
| "wait" | "nav2_behaviors::Wait" |

## Spin 行为参数（Spin Behavior Parameters）

Spin 距离由 action 请求指定。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `simulate_ahead_time` | double | 2.0 | 向前预测碰撞的时间（秒）。 |
| `max_rotational_vel` | double | 1.0 | 最大旋转速度（rad/s）。 |
| `min_rotational_vel` | double | 0.4 | 最小旋转速度（rad/s）。 |
| `rotational_acc_lim` | double | 3.2 | 最大旋转加速度（rad/s²）。 |
| `enable_stamped_cmd_vel` | bool | true | 是否使用 `geometry_msgs::msg::Twist` 或 `geometry_msgs::msg::TwistStamped` 速度数据。true 使用 TwistStamped，false 使用 Twist。 |

> **注意**
>
> 该参数在 Jazzy 及更早版本中默认为 `false`！Kilted 及更新版本默认使用 `TwistStamped`。

## BackUp 行为参数（BackUp Behavior Parameters）

Backup 距离、速度与 `time_allowance` 由 action 请求指定。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `simulate_ahead_time` | double | 2.0 | 向前预测碰撞的时间（秒）。 |
| `enable_stamped_cmd_vel` | bool | true | 是否使用 `geometry_msgs::msg::Twist` 或 `geometry_msgs::msg::TwistStamped` 速度数据。true 使用 TwistStamped，false 使用 Twist。 |
| `backup.acceleration_limit` | double | 2.5 | 最大加速度限制（m/s²）。该参数限制后退时速度增加的速率。 |
| `backup.deceleration_limit` | double | -2.5 | 最大减速度限制（m/s²）。负值。该参数限制后退时速度降低的速率。 |
| `backup.minimum_speed` | double | 0.10 | 最小移动速度，即机器人行为的死区速度（m/s）。正值。 |

> **注意**
>
> `enable_stamped_cmd_vel` 在 Jazzy 及更早版本中默认为 `false`！Kilted 及更新版本默认使用 `TwistStamped`。

## DriveOnHeading 行为参数（DriveOnHeading Behavior Parameters）

DriveOnHeading 的距离、速度与 `time_allowance` 由 action 请求指定。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `simulate_ahead_time` | double | 2.0 | 向前预测碰撞的时间（秒）。 |
| `enable_stamped_cmd_vel` | bool | true | 是否使用 `geometry_msgs::msg::Twist` 或 `geometry_msgs::msg::TwistStamped` 速度数据。true 使用 TwistStamped，false 使用 Twist。 |
| `bond_heartbeat_period` | double | 0.25 | lifecycle node bond 机制的发布周期（/bond 话题）。若小于等于 0.0 则禁用。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |
| `drive_on_heading.acceleration_limit` | double | 2.5 | 最大加速度限制（m/s²）。 |
| `drive_on_heading.deceleration_limit` | double | -2.5 | 最大减速度限制（m/s²）。负值。 |
| `drive_on_heading.minimum_speed` | double | 0.10 | 最小移动速度，即机器人行为的死区速度（m/s）。正值。 |

> **注意**
>
> `enable_stamped_cmd_vel` 在 Jazzy 及更早版本中默认为 `false`！Kilted 及更新版本默认使用 `TwistStamped`。

## AssistedTeleop 行为参数（AssistedTeleop Behavior Parameters）

AssistedTeleop 的 `time_allowance` 由 action 请求指定。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `projection_time` | double | 1.0 | 向前预测碰撞的时间（秒）。 |
| `simulation_time_step` | double | 0.1 | 投影的时间步长（秒）。 |
| `cmd_vel_teleop` | string | cmd_vel_teleop | 监听遥操作消息的话题。 |
| `enable_stamped_cmd_vel` | bool | true | 是否使用 `geometry_msgs::msg::Twist` 或 `geometry_msgs::msg::TwistStamped` 速度数据。true 使用 TwistStamped，false 使用 Twist。 |

> **注意**
>
> `enable_stamped_cmd_vel` 在 Jazzy 及更早版本中默认为 `false`！Kilted 及更新版本默认使用 `TwistStamped`。

## 示例（Example）

```
behavior_server:
  ros__parameters:
    local_costmap_topic: local_costmap/costmap_raw
    local_footprint_topic: local_costmap/published_footprint
    global_costmap_topic: global_costmap/costmap_raw
    global_footprint_topic: global_costmap/published_footprint
    cycle_frequency: 10.0
    behavior_plugins: ["spin", "backup", "drive_on_heading", "wait", "assisted_teleop"]
    spin:
      plugin: "nav2_behaviors::Spin" # In Iron and older versions, "/" was used instead of "::"
    backup:
      plugin: "nav2_behaviors::BackUp" # In Iron and older versions, "/" was used instead of "::"
    drive_on_heading:
      plugin: "nav2_behaviors::DriveOnHeading" # In Iron and older versions, "/" was used instead of "::"
    wait:
      plugin: "nav2_behaviors::Wait" # In Iron and older versions, "/" was used instead of "::"
    assisted_teleop:
      plugin: "nav2_behaviors::AssistedTeleop" # In Iron and older versions, "/" was used instead of "::"
    local_frame: odom
    global_frame: map
    robot_base_frame: base_link
    transform_tolerance: 0.1
    simulate_ahead_time: 2.0
    max_rotational_vel: 1.0
    min_rotational_vel: 0.4
    rotational_acc_lim: 3.2
    enable_stamped_cmd_vel: true  # default false in Jazzy or older

```

---

返回 [Configuration Guide](../index.md)
