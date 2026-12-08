# Eloquent to Foxy（从 Eloquent 到 Foxy）

> 原文：[migration/Eloquent.html](https://docs.nav2.org/migration/Eloquent.html)

从 ROS 2 Eloquent 迁移到 Foxy 时，Nav2 还引入了许多稳定性改进，此处不再逐一展开。
但需特别说明终端噪声的减少。
启动时的 TF2 变换超时错误与警告已 largely 移除或节流，更易处理。
此外，costmap 2d 中 message filter 填满导致消息被丢弃的问题也已解决。

## General（通用）

lifecycle manager 拆分为两个独立的 lifecycle manager：
`navigation_lifecycle_manager` 与 `localization_lifecycle_manager`。
这样每个进程拥有各自的管理器，用户可在 SLAM 与定位之间切换而不影响 Navigation。
同时也减少了 `nav2_bringup` 中的冗余代码。

lifecycle manager 现在还包含到各 lifecycle server 的 `Bond` 连接。
这意味着若某 server 崩溃或退出，lifecycle manager 会持续检查并将 lifecycle 节点 transition down，以保证安全。
这在运行时充当 watchdog，与 lifecycle manager 在 active 状态间 transition up/down 互为补充。详见[此 PR](https://github.com/ros-navigation/navigation2/pull/1894)。

修复了 BT navigator 中一个罕见问题：可能因异步问题而崩溃。
因此，每个导航请求都会创建新的 behavior tree，而不是重置已有 tree。
创建 tree 会引入少量延迟。
在下一发行版前会考虑降低该延迟的方案。

## Server Updates（服务器更新）

所有插件服务器（controller、planner、recovery）现均支持多个插件。
可通过加载插件 map，将插件名称映射到预期用例来实现。
每个服务器定义参数，用于指定要加载的插件名称列表。

| Server Name | Plugin Parameter |
| --- | --- |
| Controller Server | progress_checker_plugin |
| Controller Server | goal_checker_plugin |
| Controller Server | controller_plugins |
| Planner Server | planner_plugins |
| Recovery Server | recovery_plugins |
| Costmap Node | plugins |

要映射到特定名称的插件类型，须在每个服务器插件列表中定义的每个名称的插件命名空间内，用 `plugin` 参数定义。
插件参数列表中的每个名称都应有 `plugin` 参数。

示例：`controller_server` 定义参数 `controller_plugins`，可列出插件名称：

```
controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath", "DynamicFollowPath"]
    FollowPath:
      plugin: "dwb_core/DWBLocalPlanner"
      max_vel_x: 0.26
    DynamicFollowPath:
      plugin: "teb_local_planner/TEBLocalPlanner"
      max_vel_x: 0.5

```

`FollowPath` controller 类型为 `dwb_local_planner/DWBLocalPlanner`，`DynamicFollowPath` 类型为 `teb_local_planner/TEBLocalPlanner`。
每个插件在其命名空间内加载参数，例如 `FollowPath.max_vel_x`，而不是在服务器命名空间内全局加载。
这样可让同类型插件使用不同参数，并减少参数名冲突。

相对 ROS 1 更新，DWB 包含新参数，[详见此处](https://github.com/ros-navigation/navigation2/pull/1501)。
此外，controller 与 planner 接口在初始化时增加了 `std::string name` 参数。
加入该参数是为了让插件知道应加载参数的命名空间。
例如，controller 要找到参数 `FollowPath.max_vel_x`，必须得到其名称 `FollowPath`。
所有插件都应在给定名称的命名空间中查找参数。

## New Plugins（新插件）

新增许多 behavior tree 节点。
这些节点现已是 BT 插件，可在运行时通过 behavior tree cpp v3 动态加载。
默认 behavior tree 已升级：导航目标被 preempt 时停止 recovery 行为并触发 replanning。
完整列表见 `nav2_behavior_tree`，或 [Navigation Plugins（导航插件）](../navigation-plugins/index.md) 中的当前 BT 插件列表及说明。
这些插件在 `nav2_bt_navigator` 中设为默认，但可通过 `bt_plugins` 参数覆盖以包含你的特定插件。

原始 GitHub ticket：

- [DistanceController](https://github.com/ros-navigation/navigation2/pull/1699)
- [SpeedController](https://github.com/ros-navigation/navigation2/pull/1744)
- [GoalUpdatedCondition](https://github.com/ros-navigation/navigation2/pull/1712)
- [DistanceTraveledCondition](https://github.com/ros-navigation/navigation2/pull/1705)
- [TimeExpiredCondition](https://github.com/ros-navigation/navigation2/pull/1705)
- [UpdateGoal](https://github.com/ros-navigation/navigation2/pull/1859)
- [TruncatePath](https://github.com/ros-navigation/navigation2/pull/1859)
- [IsBatteryLowCondition](https://github.com/ros-navigation/navigation2/pull/1974)
- [ProgressChecker](https://github.com/ros-navigation/navigation2/pull/1857)
- [GoalChecker](https://github.com/ros-navigation/navigation2/pull/1857)

## Map Server Re-Work（Map Server 重构）

`map_saver` 被重构并分为两部分：CLI 与 server。
CLI 部分是命令行工具：监听 incoming map topic，将地图保存一次到文件后结束。该部分几乎未改动：CLI 可执行文件从 `map_saver` 重命名为 `map_saver_cli`，功能不变。
server 是新增部分。它在后台 spin，可通过 `save_map` service 持续保存地图。每次 service 请求会尝试监听 incoming map topic，接收消息后写入文件。

`map_server` 大幅简化与清理。`OccGridLoader` 与 `MapServer` 类合并，因 foreseeable future 内只打算处理一种 `OccupancyGrid` 消息。

Map Server 现新增 `map_io` 动态库。保存/加载 `OccupancyGrid` 消息的函数从 `map_server` 与 `map_saver` 移至此。即使未启动 Map Server 节点，外部 ROS 2 代码也可轻松调用这些函数。

`map_loader` 已从 `nav2_util` 完全移除。其功能已在 `map_io` 中。请在代码中改用 `map_io`。

更多信息见[原始 GitHub ticket](https://github.com/ros-navigation/navigation2/issues/1010)与 [Map Server README](https://github.com/ros-navigation/navigation2/blob/main/nav2_map_server/README.md)。

## New Particle Filter Messages（新粒子滤波消息）

新增粒子云粒子滤波消息，包含粒子权重与位姿。`nav2_msgs/Particle` 定义粒子云中单个粒子的位姿与权重。`nav2_msgs/ParticleCloud` 定义一组粒子，每个粒子有位姿与权重。

`AMCL` 现在将粒子云发布为 `nav2_msgs/ParticleCloud`，而不是 `geometry_msgs/PoseArray`。

[详见此处。](https://github.com/ros-navigation/navigation2/pull/1677)

## Selection of Behavior Tree in each navigation action（各导航 action 中选择 Behavior Tree）

`NavigateToPose` action 现可在 action 请求中通过 `string behavior_tree` 字段选择 `bt_navigator` 执行导航 action 所用的 behavior tree。该字段表示将用于执行 action 的 xml 文件的绝对路径。若未指定文件（留空），则使用 `default_bt_xml_filename` 参数指定的默认 behavior tree。

该功能在 [ticket #1780](https://github.com/ros-navigation/navigation2/issues/1780) 中讨论，并在 [pull request #1784](https://github.com/ros-navigation/navigation2/pull/1784) 中实现。

## FollowPoint Capability（FollowPoint 能力）

新增 behavior tree `followpoint.xml`。该 behavior tree 使机器人跟踪动态生成的点，并与目标保持一定距离。可用于移动目标跟随机动。

该功能在 [ticket #1660](https://github.com/ros-navigation/navigation2/issues/1660) 中讨论，并在 [pull request #1859](https://github.com/ros-navigation/navigation2/issues/1859) 中实现。

## New Costmap Layer（新 Costmap Layer）

range sensor costmap 已移植到 navigation2，为 `nav2_costmap_2d::RangeSensorLayer`。它使用与 [ROS1](http://wiki.ros.org/range_sensor_layer) layer 相同的概率模型以及大部分相同接口。参数文档已加入 docs/parameters 与 docs.nav2.org 的 [Configuration Guide（配置指南）](../configuration-guide/index.md)。

---

[← Dashing → Eloquent](01_dashing.md) | [迁移指南目录](index.md) | [Foxy → Galactic →](03_foxy.md)
