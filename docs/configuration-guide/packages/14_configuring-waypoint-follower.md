# 配置 Waypoint Follower（Configuring Waypoint Follower）

> 原文：[Configuring Waypoint Follower](https://docs.nav2.org/configuration/packages/configuring-waypoint-follower.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_waypoint_follower)。

Waypoint Follower 模块实现了使用 NavigateToPose action server 进行航点跟随的方式。它会接收一组有序航点并依次尝试导航到各航点。它还托管 waypoint task executor 插件，可在航点执行自定义行为，如等待用户指令、拍照或拾取箱子。若某航点不可达，`stop_on_failure` 参数将决定是继续下一航点还是停止。

## 参数（Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `stop_on_failure` | bool | true | 若单个航点失败，是否使 action 任务失败。若为 false，将继续前往下一航点。 |
| `loop_rate` | int | 20 | 检查当前导航任务结果的频率。 |
| `global_frame_id` | string | 'map' | robot_localization 发布的全局坐标系名称。仅 gps_waypoint_follower 使用，用于将 GPS 航点转换到此坐标系。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `bond_heartbeat_period` | double | 0.25 | lifecycle node bond 机制的发布周期（/bond 话题）。若小于等于 0.0 则禁用。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |
| `waypoint_task_executor_plugin` | string | 'wait_at_waypoint' | 定义机器人到达航点时执行任务的插件。 |

> **注意**
>
> 定义的插件命名空间需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的插件类型。

示例：

```
waypoint_follower:
  ros__parameters:
    waypoint_task_executor_plugin: "wait_at_waypoint"
    wait_at_waypoint:
      plugin: "nav2_waypoint_follower::WaitAtWaypoint"
      enabled: True
      waypoint_pause_duration: 0

```

## 提供的插件（Provided Plugins）

以下插件位于 `nav2_waypoint_follower` 命名空间内：

- [WaitAtWaypoint](https://docs.nav2.org/configuration/packages/nav2_waypoint_follower-plugins/wait_at_waypoint.html)
- [PhotoAtWaypoint](https://docs.nav2.org/configuration/packages/nav2_waypoint_follower-plugins/photo_at_waypoint.html)
- [InputAtWaypoint](https://docs.nav2.org/configuration/packages/nav2_waypoint_follower-plugins/input_at_waypoint.html)

## 默认插件（Default Plugin）

| 命名空间 | 插件 |
| --- | --- |
| "wait_at_waypoint" | "nav2_waypoint_follower::WaitAtWaypoint" |

## 示例（Example）

```
waypoint_follower:
  ros__parameters:
    loop_rate: 20
    stop_on_failure: false
    waypoint_task_executor_plugin: "wait_at_waypoint"
    introspection_mode: "disabled"
      wait_at_waypoint:
        plugin: "nav2_waypoint_follower::WaitAtWaypoint"
        enabled: True
        waypoint_pause_duration: 0

```

---

返回 [Configuration Guide](../index.md)
