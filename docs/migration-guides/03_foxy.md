# Foxy to Galactic（从 Foxy 到 Galactic）

> 原文：[migration/Foxy.html](https://docs.nav2.org/migration/Foxy.html)

从 ROS 2 Foxy 迁移到 Galactic 时，Nav2 还引入了许多稳定性改进，此处不再逐一展开。

## NavigateToPose Action Feedback updates（NavigateToPose Action 反馈更新）

NavigateToPose action 反馈有两项改进：

- `distance_remaining` 现在沿路径位姿积分，报告更准确的剩余距离。此前该字段报告当前位姿与目标位姿之间的欧氏距离。
- 新增 `estimated_time_remaining` 字段。该字段通过剩余距离除以当前速度估计剩余时间。

## NavigateToPose BT-node Interface Changes（NavigateToPose BT 节点接口变更）

NavigateToPose 输入端口已从 Point 与 Quaternion 改为 PoseStamped。

更多信息见 [Behavior Tree XML Nodes（行为树 XML 节点）](../configuration-guide/packages/03_configuring-bt-xml.md) 中的 NavigateToPose 说明。

## NavigateThroughPoses and ComputePathThroughPoses Actions Added（新增 NavigateThroughPoses 与 ComputePathThroughPoses Actions）

新增 `NavigateThroughPoses` action，类似 `NavigateToPose`。它不是前往单个位置，而是允许用户指定起点与终点之间多个硬中间位姿约束以规划通过。`planner_server` 新增 `ComputePathThroughPoses` action，通过 `N goal_poses` 处理这些请求。

`ComputePathThroughPoses` action server 接收 `N` 个目标，依次规划通过各位姿并拼接输出路径供导航使用。controller 与 navigator 不知道生成路径的语义，因此机器人在接近这些目标时不会停止或减速，而是像路径上任意其他点一样连续通过。与 `SmacPlanner` 配合时，可用于生成完全运动学可行的轨迹以通过位姿约束。

若希望在每个目标位姿处停止，请考虑使用 waypoint follower，它会在每位姿处停止，并可选执行 task 插件。

## ComputePathToPose BT-node Interface Changes（ComputePathToPose BT 节点接口变更）

新增 `start` 输入端口，可选地请求从 `start` 到 `goal` 的路径，而不是从机器人当前位置到 `goal`。

更多信息见 [Behavior Tree XML Nodes](../configuration-guide/packages/03_configuring-bt-xml.md) 中的 ComputePathToPose 说明。

## ComputePathToPose Action Interface Changes（ComputePathToPose Action 接口变更）

- 目标位姿字段 `pose` 改为 `goal`。
- 新增 PoseStamped 字段 `start`。
- 新增 bool 字段 `use_start`。

这两个附加字段在 `use_start` 为 true 时，可选地请求从 `start` 到 `goal` 的路径，而不是从机器人当前位置到 `goal`。Planner Server 做了相应变更。

## BackUp BT-node Interface Changes（BackUp BT 节点接口变更）

`backup_dist` 与 `backup_speed` 输入端口均应为正值，分别表示后退距离与后退速度。

## BackUp Recovery Interface Changes（BackUp Recovery 接口变更）

backup recovery goal 中的 `speed` 应为正值，表示后退速度。`target.x` 应为正值，表示后退距离。
两种情况下负值都会被静默取反。

## Nav2 Controllers and Goal Checker Plugin Interface Changes（Nav2 Controller 与 Goal Checker 插件接口变更）

自[此 PR 2247](https://github.com/ros-navigation/navigation2/pull/2247)起，`controller` 插件在 `computeAndPublishVelocity()` 中会获得当前导航任务所用 goal checker 的指针。目的是让 controller 能访问目标完成的预测检查，以及 goal checker 插件的状态信息。

`goal_checker` 插件还增加了 `getTolerances()` 方法。该方法允许 goal checker 持有者访问 goal checker 在目标处考虑的容差信息。`pose` 与 `velocity` 的每个字段表示目标被视为完成时各维度允许的最大误差。对于平移容差（X 与 Y 组合），X 与 Y 都会填入容差值，因为这是该维度的最大容差（假设另一维无误差）。若 goal checker 某维度没有容差，则使用 `numeric_limits<double> lowest()`。

## FollowPath goal_checker_id attribute（FollowPath 的 goal_checker_id 属性）

例如：对特定导航运动可使用比默认更精确的 goal checker。

```
<FollowPath path="{path}" controller_id="FollowPath" goal_checker_id="precise_goal_checker" server_name="FollowPath" server_timeout="10"/>

```

- 此前用 `goal_checker_plugin` 参数声明 controller_server goal_checker 的方式现已过时并移除。
- controller_server 参数现支持声明 goal checker 列表 `goal_checker_plugins`，映射到唯一标识名称，与 controller 和 planner 插件的 `FollowPath`、`GridBased` 类似。
- 当 controller_server 参数配置中定义了多个 checker 时，必须指定所选 goal checker。若只配置一个 goal_checker，即使未指定 goal_checker 也会默认选中。

下面是 controller_server 节点 goal_checker 配置示例。

```
controller_server:
  ros__parameters:
      goal_checker_plugins: ["general_goal_checker", "precise_goal_checker"]
      precise_goal_checker:
          plugin: "nav2_controller::SimpleGoalChecker"
          xy_goal_tolerance: 0.25
         yaw_goal_tolerance: 0.25
      general_goal_checker:
          plugin: "nav2_controller::SimpleGoalChecker"
          xy_goal_tolerance: 0.25

```

## Groot Support（Groot 支持）

现可使用 Groot 实时监控与编辑 behavior tree。
通过新 goal 请求动态切换 bt-xml 也已包含。
以上均未破坏任何 API。
默认启用。

## New Plugins（新插件）

`nav2_waypoint_follower` 有 action server，接收 waypoint 列表并按顺序跟踪。有时我们希望在到达这些 waypoint 时执行某些任务/行为。为此，`nav2_core` 新增通用插件接口 WaypointTaskExecutor。
用户可继承该接口实现自己的插件，在 waypoint 到达时执行更具体的任务。

`nav2_waypoint_follower` 中包含若干示例实现。`WaitAtWaypoint` 与 `PhotoAtWaypoint` 插件作为运行时加载插件包含在 `nav2_waypoint_follower` 中。`WaitAtWaypoint` 在 waypoint 到达时暂停指定毫秒数。
`PhotoAtWaypoint` 在 waypoint 到达时拍照并保存到指定目录，照片格式可通过参数配置。
支持 png、jpeg、jpg 等主要图像格式，默认格式为 `png`。

此类插件通过 `nav2_bringup/params/nav2_param.yaml` 加载，指定插件名称、类型及其参数。

```
waypoint_follower:
  ros__parameters:
    loop_rate: 20
    stop_on_failure: false
    waypoint_task_executor_plugin: "wait_at_waypoint"
      wait_at_waypoint:
        plugin: "nav2_waypoint_follower::WaitAtWaypoint"
        enabled: True
        waypoint_pause_duration: 0

```

原始 GitHub ticket：

- [WaypointTaskExecutor](https://github.com/ros-navigation/navigation2/pull/1993)
- [WaitAtWaypoint](https://github.com/ros-navigation/navigation2/pull/1993)
- [PhotoAtWaypoint](https://github.com/ros-navigation/navigation2/pull/2041)
- [InputAtWaypoint](https://github.com/ros-navigation/navigation2/pull/2049)

## Costmap Filters（Costmap 过滤器）

Galactic 中出现与空间相关对象交互的新概念 “Costmap Filters”（更多信息见 Navigation Concepts 页面）。Costmap filter 作为 costmap 插件作用于 common plugins 之上的独立 costmap。为生成 filtered costmap 并在标注区域改变机器人行为，filter 插件读取来自 filter mask 的数据，然后线性变换为 filter 空间中的 feature map。它可以是区域可通行性、最大速度限制（m/s）、机器人期望方向（度）等。变换后的 feature map 与 map/costmap、传感器数据及当前机器人位姿一起用于插件算法，以更新 resulting costmap 与机器人行为。

架构上，costmap filter 由 `CostmapFilter` 类组成，它是继承 filter 插件的基类，包含大量共性：

- `KeepoutFilter`：keep-out/安全区域 filter 插件。
- `SpeedFilter`：慢速/限速区域 filter。
- 工业场景中的 preferred lanes。该插件由 `KeepoutFilter` 覆盖（详见[对应 PR 讨论](https://github.com/ros-navigation/navigation2/issues/1522)）。

每个 costmap filter 订阅 filter info topic（由 [Costmap Filter Info Publisher Server](https://github.com/ros-navigation/navigation2/tree/main/nav2_map_server/src/costmap_filter_info) 发布），包含已加载 costmap filter 与 filter mask topic 的必要信息。`SpeedFilter` 还发布最大速度限制 [messages](https://github.com/ros-navigation/navigation2/blob/main/nav2_msgs/msg/SpeedLimit.msg)，供 Controller 强制执行，确保机器人不超过给定限制。

该概念的高层设计见[此处](https://github.com/ros-navigation/navigation2/tree/main/doc/design/CostmapFilters_design.pdf)。Costmap filter 功能在 [ticket #1263](https://github.com/ros-navigation/navigation2/issues/1263) 讨论，由 [PR #1882](https://github.com/ros-navigation/navigation2/pull/1882) 实现。以下教程有助于快速上手 `KeepoutFilter` 与 `SpeedFilter`：[Navigating with Keepout Zones（禁行区导航）](../general-tutorials/docs/13_navigation2_with_keepout_filter.md)与 [Navigating with Speed Limits（限速导航）](../general-tutorials/docs/14_navigation2_with_speed_filter.md)。

## SmacPlanner

新增软件包 `nav2_smac_planner`，包含 4 或 8 连通 2D A*，以及 Dubin 与 Reed-shepp 模型 hybrid-A*，含 smoothing、多分辨率查询等。

`nav2_smac_planner` 包含优化的模板化 A* 搜索算法，用于为多种机器人平台创建多种基于 A* 的规划器。差分驱动与全向驱动机器人使用 `SmacPlanner2D` planner，实现 cost-aware A* planner。汽车、类车与 ackermann 车辆使用 `SmacPlanner` 插件，实现 Hybrid-A* planner。该插件对曲率约束规划也有用，例如高速规划机器人时确保不会翻倒或失控打滑。

`SmacPlanner` 完整实现了 [Practical Search Techniques in Path Planning for Autonomous Driving](https://ai.stanford.edu/~ddolgov/papers/dolgov_gpp_stair08.pdf) 提出的 Hybrid-A* planner，包括 hybrid 搜索、CG smoothing、解析扩展与启发函数。

## ThetaStarPlanner

新增软件包 `nav2_theta_star_planner`，包含 2D 地图的 4 或 8 连通 Theta* 实现。

该软件包实现 Theta* Path Planner 的优化版本（具体为 [Lazy Theta* P](http://idm-lab.org/bib/abstracts/papers/aaai10b.pdf) 变体），为差分驱动与全向机器人规划任意角度路径，同时考虑 costmap 代价。当你希望以更高频率规划路径、又不需要极平滑的转角路径（可由 local planner/controller 处理）时，该插件很有用。

## RegulatedPurePursuitController

新增软件包 `nav2_regulated_pure_pursuit_controller`，包含 Pure Pursuit 算法的新变体。
还包含配置以启用 Pure Pursuit 与 Adaptive Pure Pursuit 变体。

该变体针对服务/工业机器人需求。
它按路径曲率调节线速度，有助于减少高速盲弯处的 overshoot，使运行更安全。
它比现有任何 Pure Pursuit 变体都更贴合路径。
还有启发式：接近其他障碍时减速，可在潜在碰撞附近自动减速。
还实现 Adaptive lookahead point 特性，按速度缩放以实现更大平移速度范围内的稳定行为。

还有更多功能，以上是概要。详见软件包 `README`。

## Costmap2D `current_` Usage（Costmap2D 中 `current_` 的用法）

在 costmap2D 中，ROS1 用 `current_` 表示 costmap layer 是否仍启用并 actively 处理数据。仅在传感器预期更新率未满足（数据变 stale 或无消息）时设为 `false`。它作为导航传感器停止发布时的 fail-safe。

在 galactic 中仍保留该行为，但增加额外能力。costmap 因 clearing 或其他 navigation recovery 而 reset 时也会设为 `false`。这样在 reset 后至少更新一次之前，机器人不会创建 plan 或 control effort。这样可确保在 clearing costmap 后立即请求算法运行时，不会用完全空的 costmap 创建路径或控制，从而避免潜在碰撞。

## Standard time units in parameters（参数中的标准时间单位）

为严格遵循 REP-103 中的 SI 单位，以下节点修改为在所有参数中一致使用秒。可在各节点名称下查看哪些参数从毫秒改为秒。

- lifecycle manager
  - `bond_timeout_ms` 改为秒单位的 `bond_timeout`
- smac planner
  - `max_planning_time_ms` 改为秒单位的 `max_planning_time`
- map saver
  - `save_map_timeout`（秒）

## Ray Tracing Parameters（射线追踪参数）

射线追踪功能增加最小 range 参数，从该距离开始 ray tracing 以清除障碍，避免错误清除离机器人过近的障碍。该问题在 [ROS Answers](https://answers.ros.org/question/355150/obstacles-in-sensor-deadzone/) 中提及。现有参数 `raytrace_range` 重命名为 `raytrace_max_range` 以反映其功能。重命名参数及其所属插件如下。变更见[此 pull request](https://github.com/ros-navigation/navigation2/pull/2126)。

- obstacle_layer plugin
  - `raytrace_min_range`：控制 ray tracing 从 costmap 清除障碍的最小 range
  - `raytrace_max_range`：控制 ray tracing 清除障碍的最大 range
- voxel_layer plugin
  - `raytrace_min_range`：控制 ray tracing 从 costmap 清除障碍的最小 range
  - `raytrace_max_range`：控制 ray tracing 清除障碍的最大 range

## Obstacle Marking Parameters（障碍标记参数）

障碍标记增加最小 range 参数，从该距离开始在 costmap 上标记障碍，防止因噪声与错误测量在 costmap 上添加障碍。该修改与 raytracing 参数变更相关。重命名参数、新增参数及其所属插件如下。

- obstacle_layer plugin
  - `obstacle_min_range`：控制从 costmap 标记障碍的最小 range
  - `obstacle_max_range`：控制标记障碍的最大 range
- voxel_layer plugin
  - `obstacle_min_range`：控制从 costmap 标记障碍的最小 range
  - `obstacle_max_range`：控制标记障碍的最大 range

## Recovery Action Changes（Recovery Action 变更）

recovery actions `Spin` 与 `BackUp` 已修改：若 recovery action 因潜在碰撞而 abort，会正确返回 `FAILURE`。此前这些 action 错误地总是返回 `SUCCESS`。该变更影响下游 action client，例如默认 behavior tree。变更见[此 pull request 1855](https://github.com/ros-navigation/navigation2/pull/1855)。

## Default Behavior Tree Changes（默认 Behavior Tree 变更）

默认 behavior tree（BT）`navigate_w_replanning_and_recovery.xml` 已更新，允许在 recovery 之间 replanning。变更见[PR 1855](https://github.com/ros-navigation/navigation2/pull/1855)。此外，替代 BT `navigate_w_replanning_and_round_robin_recovery.xml` 因与更新后的默认 BT 相似而被移除。

## NavFn Planner Parameters（NavFn Planner 参数）

NavFn Planner 的 3 个参数（`tolerance`、`use_astar`、`allow_unknown`）现可在运行时重配置。变更见[此 pull request 2181](https://github.com/ros-navigation/navigation2/pull/2181)。

## New ClearCostmapExceptRegion and ClearCostmapAroundRobot BT-nodes（新增 ClearCostmapExceptRegion 与 ClearCostmapAroundRobot BT 节点）

ClearEntireCostmap action 节点已实现，但调用 Costmap 2D 姊妹 service `(local_or_global)_costmap/clear_except_(local_or_global)_costmap` 与 `clear_around_(local_or_global)_costmap` 的 ClearCostmapExceptRegion 与 ClearCostmapAroundRobot BT 节点此前缺失，现已类似实现。两者都暴露 `reset_distance` 输入端口。更多信息见 [Behavior Tree XML Nodes](../configuration-guide/packages/03_configuring-bt-xml.md) 中的 ClearCostmapExceptRegion 与 ClearCostmapAroundRobot。变更见[此 pull request 2204](https://github.com/ros-navigation/navigation2/pull/2204)。

## New Behavior Tree Nodes（新 Behavior Tree 节点）

新增 behavior tree 节点，可在运行时通过 behavior tree cpp v3 动态加载。
完整列表见 `nav2_behavior_tree`，或 [Navigation Plugins](../navigation-plugins/index.md) 中的当前 BT 插件列表及说明。
这些插件在 `nav2_bt_navigator` 中设为默认，但可通过 `bt_plugins` 参数覆盖。

原始 GitHub ticket：

- [SingleTrigger](https://github.com/ros-navigation/navigation2/pull/2236)
- [PlannerSelector](https://github.com/ros-navigation/navigation2/pull/2249)
- [ControllerSelector](https://github.com/ros-navigation/navigation2/pull/2266)
- [GoalCheckerSelector](https://github.com/ros-navigation/navigation2/pull/2269)
- [NavigateThroughPoses](https://github.com/ros-navigation/navigation2/pull/2271)
- [RemovePassedGoals](https://github.com/ros-navigation/navigation2/pull/2271)
- [ComputePathThroughPoses](https://github.com/ros-navigation/navigation2/pull/2271)

此外，behavior tree 节点已修改为包含各自的 local executor，用于 spin actions、topics、services 等，确保每个 behavior tree 节点相互独立（例如在一个 BT 节点中 spin 不会触发另一个中的 callback）。

## sensor_msgs/PointCloud to sensor_msgs/PointCloud2 Change（sensor_msgs/PointCloud 到 sensor_msgs/PointCloud2 变更）

由于 [sensor_msgs/PointCloud](https://docs.ros2.org/foxy/api/sensor_msgs/msg/PointCloud.html) 已弃用，发布 sensor_msgs/PointCloud 的 topic 已改为 sensor_msgs/PointCloud2。这些 topic 及其信息如下。

- `nav2_costmap_2d` 软件包 `voxel_layer` 插件中的 `clearing_endpoints` topic
- `nav2_costmap_2d` 软件包 `costmap_2d_cloud` 节点中的 `voxel_marked_cloud` 与 `voxel_unknown_cloud` topic
- `dwb_core` 软件包 `publisher.cpp` 的 `cost_cloud` topic

变更见 [pull request 2263](https://github.com/ros-navigation/navigation2/pull/2263)。

## ControllerServer New Parameter failure_tolerance（ControllerServer 新参数 failure_tolerance）

Controller Server 新增参数 `failure_tolerance`，用于容忍 controller 插件异常而不立即失败。类似 ROS(1) Nav 中的 `controller_patience`。说明见 [Controller Server（控制器服务器）](../configuration-guide/packages/05_configuring-controller-server.md)。
变更见[此 pull request 2264](https://github.com/ros-navigation/navigation2/pull/2264)。

## Removed BT XML Launch Configurations（移除 BT XML Launch 配置）

用于 CLI 设置 behavior tree XML 文件的 launch python 配置已移除。应改用 yaml 文件设置该值。若在大规模部署中 yaml 文件 `path` 不一致，可在父 launch 文件中使用 `RewrittenYaml` 工具，通过 `get_shared_package_path()` 目录查找器（或像以前在 python3 中那样）重映射默认 XML 路径。

map subscription QoS 的 launch 配置也已移除，请使用参数文件。
变更见[此 pull request 2295](https://github.com/ros-navigation/navigation2/pull/2295)。

## Nav2 RViz Panel Action Feedback Information（Nav2 RViz Panel Action 反馈信息）

Nav2 RViz Panel 现显示 `nav2_msgs/NavigateToPose` 与 `nav2_msgs/NavigateThroughPoses` actions 发布的 action 反馈。
用户可直接在 RViz panel 中查看预计到达时间、到目标剩余距离、导航开始以来经过时间，以及导航 action 期间执行的 recovery 次数。
该功能见[此 pull request 2338](https://github.com/ros-navigation/navigation2/pull/2338)。

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/foxy/assets/panel_feedback.gif" alt="panel-feedback.gif" width="800">

---

[← Eloquent → Foxy](02_eloquent.md) | [迁移指南目录](index.md) | [Galactic → Humble →](04_galactic.md)
