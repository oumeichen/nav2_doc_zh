# Jazzy to Kilted（从 Jazzy 到 Kilted）

> 原文：[migration/Jazzy.html](https://docs.nav2.org/migration/Jazzy.html)

从 ROS 2 Jazzy 迁移到 Kilted 时，Nav2 还加入了多项稳定性改进，本文不再逐一说明。

## Nav2 Route Server

`nav2_route` 中的 Route Server 实现通过预定义导航图计算 route 的 server，而非像 Planner Server 那样使用 freespace planning。
它可完全替代 freespace planning 以紧密跟随特定 route，或通过长距离 routing 增强 global planner。
此时 planner 仅对 route 未来必要部分，结合局部环境信息生成可行路径。

这对工业应用很有用：机器人应在已知区域、车道和/或 route 内确定性规划，而非自由全局导航。
也适用于户外导航，如城市道路或自然环境中长距离移动。

它还包含 tracking 功能，跟踪 route 进度并提供实时状态反馈，并在各节点与边事件触发上下文操作（变速、开灯等）。

配置见 [Route Server](https://docs.nav2.org/configuration/packages/configuring-route-server.html#configuring-croute-server)，以及生成 graph 与使用的教程，示例 graph 见 `nav2_bringup` 与 `nav2_route`。

## BehaviorTree error_msg

[PR #4459](https://github.com/ros-navigation/navigation2/pull/4459) 为所有 action result 消息添加 `error_msg`，
[PR #4460](https://github.com/ros-navigation/navigation2/pull/4460) 在 bt_navigator 中捕获并传播 `error_msg` result 字符串。
BT Navigator 引入新参数 `error_code_name_prefixes`，且为 `error_code_names` 的**强制**替代。

换言之，若仍存在 `error_code_names` 参数，启动时将作为运行时异常被拒绝，**必须**移除。

配置正确且行为树 XML 相应修改后，error code 与上下文 error message 会传播到 Nav2 action server 请求的 Result 消息中。

这使应用客户端在调用 Nav2 或其 server 时，能处理比单纯 error code 更具体的错误，并查看上下文信息。

基于行为树的 Navigator Action 请求需增强支持 `error_code_id` 与 `error_msg` 输出端口的 BT 元素。

对应属性值必须使用端口变量名，将相关 `error_code_names_prefix` 与后缀 `_error_code`、`_error_msg` 组合。

以下 `error_code_names` 参数示例**必须**替换：

```
error_code_names:
  - compute_path_error_code
  - follow_path_error_code

```

替换为 `error_code_name_prefixes`，为当前内置 action server 集合指定前缀：

```
error_code_name_prefixes:
  - assisted_teleop
  - backup
  - compute_path
  - dock_robot
  - drive_on_heading
  - follow_path
  - nav_thru_poses
  - nav_to_pose
  - spin
  - route
  - undock_robot
  - wait

```

以下示例展示应如何修改行为树配置，将 error message 与 code 传播到 BT navigator result：

```
<ComputePathToPose goal="{goal}" path="{path}" planner_id="{selected_planner}" error_code_id="{compute_path_error_code}" error_msg="{compute_path_error_msg}"/>
<FollowPath path="{path}" controller_id="{selected_controller}" error_code_id="{follow_path_error_code}" error_msg="{follow_path_error_msg}"/>
<Spin spin_dist="1.57" error_code_id="{spin_error_code}" error_msg="{spin_error_msg}"/>
<Wait wait_duration="5.0" error_code_id="{wait_error_code}" error_msg="{wait_error_msg}"/>
<BackUp backup_dist="0.30" backup_speed="0.15" error_code_id="{backup_error_code}" error_msg="{backup_error_msg}"/>
<DriveOnHeading dist_to_travel="2.0" speed="0.2" time_allowance="12" error_code_id="{drive_on_heading_error_code}" error_msg="{drive_on_heading_error_msg}"/>
<UndockRobot dock_type="{dock_type}" error_code_id="{undock_robot_error_code}" error_msg="{undock_robot_error_msg}" />
<DockRobot dock_id="{dock_id}" error_code_id="{dock_robot_error_code}" error_msg="{dock_robot_error_msg}"/>
<NavigateToPose goal="{picking_location}" error_code_id="{nav_to_pose_error_code}" error_msg="{nav_to_pose_error_msg}"/>

```

在行为树 XML 中为 `error_code_id` 与 `error_msg` 显式指定 `error_code_names_prefix`，提供配置级间接层，以解决内置 Nav2 与第三方 action server 之间的 namespace 冲突。

若系统中存在自定义 `BTActionServer`、`BehaviorTreeNavigator` 或相关 task server 的 BT 节点，请查阅 PR 并更新文件以支持 error code 传播。

## TwistStamped 默认 CmdVel 变更

在 Kilted 及更新版本中，所有 `Twist` 发布者与订阅者的默认 `cmd_vel` topic 改为 `TwistStamped`，以支持更广泛的应用，
并允许拒绝过时的速度消息，在某些应用中很有用。
机器人现应订阅 `TwistStamped` 而非 `Twist`，并相应更新仿真。
topic 名称不变。

可通过在涉及 Twist 订阅或发布的各节点的 `nav2_params.yaml` 中将 `enable_stamped_cmd_vel` 设为 `false` 来禁用。
各节点如何配置该参数见配置指南。

Gazebo 仿真迁移示例见 [Turtlebot 3 与 4 的以下 pull request](https://github.com/ros-navigation/nav2_minimal_turtlebot_simulation/pull/16)。

## 新 Nav2 Loopback Simulator

`nav2_loopback_sim` 是独立 simulator，为无物理仿真创建“loopback”，替代机器人硬件与物理 simulator（Gazebo、Bullet、Isaac Sim 等）。
它根据 command velocity 输出请求计算机器人 odometry，形成完美的“无摩擦平面”式仿真，适用于单元测试、系统测试、高层系统研发、在不关注定位精度或系统动力学的情况下测试行为，以及多机器人仿真。

## 静态基础设施或动态 Docking

[PR #4627](https://github.com/ros-navigation/navigation2/pull/4627) 在 nav2 docking server 中新增 docking plugin 类型与逻辑，支持非充电 dock 类型。
用户可将 docking 位置指定为静态基础设施（如传送带）或动态 docking 位置（如托盘）。
还包含新 docking plugin `simple_non_charging_dock` 以演示新 docking server 能力。

## 用于 Docking 的新 RViz 面板

[PR #4458](https://github.com/ros-navigation/navigation2/pull/4458) 新增 RViz 面板，用于与 Docking Server 交互。

该面板允许用户：

- 将机器人 dock 到充电器，选择 dock id 或 dock pose 与 type，并可设置是否导航到 staging pose。
- 从充电器 undock 机器人。

面板显示 `nav2_msgs/DockRobot` 与 `nav2_msgs/UndockRobot` action 发布的 goal 状态与 feedback。用户可查看已用时间、重试次数、action 当前状态（staging、controlling 等）以及 action 的 error code。

插件工作 demo：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/jazzy/assets/docking_panel.gif" alt="docking_panel.gif" width="800">

> **注意**
>
> 若 docking server 不可用，dock type 的下拉列表将为空。

## BT Nodes Changes（行为树节点变更）

新增 BT 节点列表：

- `GetPoseFromPath`：从输入 path 获取特定 pose 的 action。
- `RemoveInCollisionGoals`：移除 cost 高于阈值的 waypoint 的 action。
- `IsStopped`：检查机器人在一定 duration 内是否停止的条件节点。

现有 BT 节点变更：

- `GoalUpdater`：现也支持更新 goal 列表（对 NavigateThroughPoses 接口有用）。

## 用于 Costmap Cost Cell 检查的新 RViz 工具

[PR #4546](https://github.com/ros-navigation/navigation2/pull/4546) 新增 RViz 工具，可获取 costmap cost cell 的 cost，并提供 service 获取 footprint pose 处 cost cell 的 cost。

用法：

- 使用 costmap rviz 工具点击 costmap 任意点，检索并显示该 cell 的 cost 值。
- 可使用 `nav2_msgs/GetCosts` service 获取 footprint pose 处的 cost。

工具工作 demo：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/jazzy/assets/rviz_costmap_cost_tool.gif" alt="rviz_costmap_cost_tool.gif" width="800">

> **注意**
>
> 若 costmap service 不可用，工具将无法获取并显示 cost 值。

## 修复可视化闪烁

[PR #4561](https://github.com/ros-navigation/navigation2/pull/4561) 为 Costmap2DROS 引入 `map_vis_z` 参数，将地图略微置于默认平面下方，以消除 rviz 可视化闪烁。

默认值：

- map_vis_z: 0.0

无闪烁的最小值：

- map_vis_z: -0.008

修复前：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/jazzy/assets/fix_flickering_visualization_before.png" alt="fix_flickering_visualization_before.png" width="800">

修复后：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/jazzy/assets/fix_flickering_visualization_after.png" alt="fix_flickering_visualization_after.png" width="800">

## 通过 DWB trajectory 限制速度的选项

[PR #4663](https://github.com/ros-navigation/navigation2/pull/4663) 为 DWB local planner 引入 `limit_vel_cmd_in_traj` 参数，允许根据机器人当前速度限制 trajectory 生成中使用的速度。

默认值：

- false

## 在 goal 退出时禁用零速度发布的选项

[PR #4675](https://github.com/ros-navigation/navigation2/pull/4675) 为 [Controller server](https://docs.nav2.org/configuration/packages/configuring-controller-server.html#controller-server) 引入 `publish_zero_velocity` 参数，以在 goal 退出时禁用零速度发布。

默认值：

- true

## Rotation Shim 脱离阈值

rotation shim controller 中引入参数 `angular_disengage_threshold`，作为 rotation 脱离的新阈值。
此前会旋转直到 `angular_dist_threshold`；现在可旋转直到 `angular_disengage_threshold`，若需要可设得更接近路径朝向。

## Docking Server 新增可选碰撞检测

[PR #4752](https://github.com/ros-navigation/navigation2/pull/4752) 为 [Docking server](https://docs.nav2.org/configuration/packages/configuring-docking-server.html#docking-server) 新增可选碰撞检测，检查机器人与 dock 之间的碰撞。

默认值：

- true

## 重构多机器人 bringup 与配置文件以使用 namespace

[PR #4715](https://github.com/ros-navigation/navigation2/pull/4715) 重构多机器人 bringup 与 namespace 用法，开箱即用兼容 ROS namespace 并移除自定义逻辑，具体包括：

- `nav2_bringup` launch 文件已移除 `use_namespace` 参数。`namespace` 参数将始终使用，默认为 `/` 表示“全局 namespace”。
- 现有一个 rviz 配置文件同时用于普通与带 namespace 的机器人。topic 已改为相对路径（即 `/map` → `map`），rviz `namespace` 将自动添加。
- 现有一个 `nav2_params.yaml` 同时用于单机器人与多机器人 bringup。所有 topic 已改为相对路径（即 `/scan` → `scan`）。

注意部分 plugin / 节点可能有自己的 local namespace。例如 `CostmapLayer` 位于 `/ns/[layer_name]` namespace。对此新增函数 `joinWithParentNamespace`，确保拼接相对路径得到 `/ns/topic_name` 而非 `/ns/[layer_name]/topic_name`。

若用例不需要多机器人，在 `nav2_params.yaml` 与 rviz 配置中保留绝对路径可维持现有行为。

例如，若在 `local_costmap` 的 `voxel_layer` 中指定 `topic: scan`，并以 `tb4` namespace 启动 bringup：

- 用户选择的 namespace 为 `tb4`。
- 用户选择的 topic 为 `scan`。
- topic 将 remap 为 `/tb4/scan`，不含 `local_costmap`。
- 若不希望应用节点 namespace，请使用全局 topic `/scan`。

## 从 Costmap 节点移除全局 map_topic

[PR #4715](https://github.com/ros-navigation/navigation2/pull/4715) 从 `Costmap2DROS` 节点移除了全局 `map_topic` 参数。该参数仅用于 `StaticLayer`，应作为 `StaticLayer` 的局部参数定义，例如：

```
global_costmap:
  global_costmap:
    ros__parameters:
      [...]
      # 不再支持
      map_topic: my_map
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: True
        # 应改为如下方式
        map_topic: my_map

```

## 简化 Costmap2DROS 构造函数

以下 `Costmap2DROS` 构造函数已移除：

```
explicit Costmap2DROS(
 const std::string & name,
 const std::string & parent_namespace,
 const std::string & local_namespace,
 const bool & use_sim_time);

explicit Costmap2DROS(const std::string & name, const bool & use_sim_time = false);

```

已合并为单一构造函数：

```
explicit Costmap2DROS(
 const std::string & name,
 const std::string & parent_namespace = "/",
 const bool & use_sim_time = false);

```

`local_namespace` 参数已移除，现自动设为节点名称（与第二个被移除的构造函数行为一致）。
`parent_namespace` / `use_sim_time` 均提供默认值，仍可仅通过名称创建 `Costmap2DROS` 对象。

## DriveOnHeading、BackUp 与 Spin Action 中禁用碰撞检测的选项

[PR #4785](https://github.com/ros-navigation/navigation2/pull/4785) 为 DriveOnHeading、BackUp 与 Spin action 新增布尔参数 `disable_collision_checks`，可选禁用碰撞检测。
例如，在已知障碍物存在时仍希望移动机器人时很有用。

默认值：

- false

## 新 Plugin Container Layer

[PR #4781](https://github.com/ros-navigation/navigation2/pull/4781) 新增 costmap layer plugin 类型，支持将不同 costmap layer 分组到单一 costmap layer 下。这样可将不同隔离的 costmap layer 组合置于一个父 costmap 下，而非当前实现那样无差别合并所有 costmap layer。

## Graceful Controller 的迭代目标选择

[PR #4795](https://github.com/ros-navigation/navigation2/pull/4795) 更新 `nav2_graceful_controller` 以迭代选择 motion target。这是大幅重构，显著改善 controller 性能。`motion_target_dist` 参数已替换为 `min_lookahead` 与 `max_lookahead`。其他变更包括：

- 改进底层控制律的 `k_phi`、`k_delta`、`beta` 默认值。
- 若 plan 缺少朝向，自动创建。
- 新增 `v_angular_min_in_place` 参数，避免机器人因机械限制在旋转时卡住。
- `final_rotation` 重命名为 `prefer_final_rotation`，行为略有变化。

## Turtlebot 3 多机器人 launch 文件符合 ROS 2 launch 语法

[PR #5000](https://github.com/ros-navigation/navigation2/pull/5000) 更新 `cloned_multi_tb3_simulation_launch.py`，使 robots 解析符合 ROS 2 launch 文件标准。用户现可通过 `launch_arguments` 从其他 launch 文件传入 `robots`，旧版不支持。

在另一 launch 文件中 include `cloned_multi_tb3_simulation_launch.py` 的示例：

```
IncludeLaunchDescription(
    PythonLaunchDescriptionSource(
        os.path.join(get_package_share_directory('nav2_bringup'), "launch", "cloned_multi_tb3_simulation_launch.py")
    ),
    launch_arguments={"robots": "{name: 'robot1', pose: {x: 0.5, y: 0.5, yaw: 1.5707}}"}.items(),
)

```

## ComputePathThroughPoses、NavigateThroughPoses 等 BT 节点现使用 nav_msgs/Goals 而非 vector&lt;PoseStamped&gt;

[PR #269](https://github.com/ros2/common_interfaces/pull/269) 在 nav_msgs 包中引入新消息类型 Goals。
[PR #4980](https://github.com/ros-navigation/navigation2/pull/4980) 将所有 PoseStamped 集合迁移为使用 nav_msgs::msg::Goals。最 notably，`NavigateThroughPoses.action` 与 `ComputePathThroughPoses.action` 已更新为使用 nav_msgs/Goals。
由于 nav_msgs/Goals 包含 header，pose 现通过 `NavigateThroughPoses.poses.goals` 而非 `NavigateThroughPoses.poses` 访问，或 `ComputePathThroughPoses.goals.goals` 而非 `ComputePathThroughPoses.poses`。使用这些接口时请相应更新代码。

## MPPI controller 使用 Eigen 库重写，性能提升 40–45%

[PR #4621](https://github.com/ros-navigation/navigation2/pull/4621) 使用 Eigen 完全重写 MPPI controller。Eigen 是支持良好的 HPC 库，更适合二维 trajectory batch 用例。未来也可能借助 Eigen 实现 GPU trajectory rollout。
MPPI Optimizer 性能提升 40–50%。MPPI Controller 现也可在不广泛支持 SIMD 指令的 ARM 处理器上运行。

## 启用 goal orientation 非特异性

[PR #4127](https://github.com/ros-planning/navigation2/pull/4127) 在 smac planner（具体为 smac planner hybrid 与 smac planner lattice）中引入两个新参数（`goal_heading_mode`、`coarse_search_resolution`），使 planner 可规划到具有多种朝向的 goal，并在一次规划调用中返回最佳路径。对可从多朝向接近 goal 的机器人很有用，用户无需分别规划各朝向。
此外，`coarse_search_resolution` 添加到 smac planner lattice，以更快搜索最佳路径。

以下为默认 `goal_heading_mode` 下 smacHybrid planner 规划路径差异示例：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/jazzy/assets/smacHybrid_with_default_goal_heading_mode.gif" alt="smacHybrid_with_default_goal_heading_mode.gif" width="800">

以下为 bidirectional `goal_heading_mode` 下 smacHybrid planner 规划路径差异示例：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/jazzy/assets/smacHybrid_with_bidirectional_goal_heading_mode.gif" alt="smacHybrid_with_bidirectional_goal_heading_mode.gif" width="800">

以下为 all_directions `goal_heading_mode` 下 smacHybrid planner 规划路径差异示例：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/jazzy/assets/smacHybrid_with_all_direction_goal_heading_mode.gif" alt="smacHybrid_with_all_direction_goal_heading_mode.gif" width="800">

## DriveOnHeading 与 BackUp behavior：新增加速度约束

[PR #4810](https://github.com/ros-navigation/navigation2/pull/4810) 为 DriveOnHeading 与 BackUp Behavior 新增 `acceleration_limit`、`deceleration_limit`、`minimum_speed` 参数。默认值如下：

- `acceleration_limit`：2.5
- `deceleration_limit`：-2.5
- `minimum_speed`：0.10

## Rotation Shim 按目标朝向减速

[PR #4864](https://github.com/ros-navigation/navigation2/pull/4864) 更新 Rotation Shim Controller，使其按目标朝向减速。机器人接近目标朝向时会减速，减少切换到 primary controller 时的 overshoot。减速由 `max_angular_accel` 参数控制。

以下参数下的 demo：

```
[...]:
  plugin: "nav2_rotation_shim_controller::RotationShimController"
  angular_dist_threshold: 1.22 # (70 degrees)
  angular_disengage_threshold: 0.05 # (3 degrees)
  rotate_to_heading_angular_vel: 0.8
  max_angular_accel: 0.5

```

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/jazzy/assets/rotation_shim_decel.gif" alt="rotation_shim_decel.gif" width="800">

## Rotation Shim 开环控制

Rotation Shim Controller 引入参数 `closed_loop`，允许用户在开环与闭环控制间选择。若为 false，rotationShimController 将上次命令速度作为下次迭代的当前速度。在加速度限制设置合理且机器人 controller 响应良好时，这是合理假设。若为 true，则使用 odometry 估计当前速度，此时源需高频率、低延迟以补偿控制延迟。

默认值：

- true

## MPPI cost critic 中的 near collision cost

[PR #4996](https://github.com/ros-navigation/navigation2/pull/4996) 为 MPPI cost critic 新增 `near_collision_cost` 参数，设置避障的最大 proximity。即使不导致碰撞，高于该值的 cost 也会应用 critical cost。

默认值：

- 253

## Service introspection

[PR #4955](https://github.com/ros-navigation/navigation2/pull/4955) 为 Nav2 栈引入 `service_introspection_mode` 参数，允许 service 内省。选项为 “disabled”、“metadata”、“contents”。

默认值：

- “disabled”

## Rotation Shim 使用 Path Orientations

Rotation Shim Controller 引入参数 `use_path_orientations`，允许用户选择使用路径点的朝向计算路径 heading，而非从路径点相对位置计算 heading。对生成含前进与倒车朝向的可行路径的 planner（如 Smac Planner）很有用。

默认值：

- false

## MPPI - 发布 Optimal Trajectory

启用 `publish_optimal_trajectory` 时，将以 `nav2_msgs/Trajectory` 形式发布完整 optimal trajectory，用于 debug、可视化和/或供其他系统注入。这不仅提供 pose 信息，还提供 MPC trajectory viapoint 的速度与时间戳，对多阶段控制系统、jerk 最小化或避障系统很有用。

## NavigateThroughPoses - 报告 waypoint 状态信息

[PR #4994](https://github.com/ros-navigation/navigation2/pull/4994) 增强 `NavigateThroughPoses` navigator，为 waypoint 提供实时状态 feedback。
引入 `WaypointStatus` 消息类型，表示 waypoint 状态：pending、complete、skipped 或 failed。
这也替代了 `WaypointFollower` 中已弃用的 `MissedWaypoint` 类型。
同时更新行为树节点 `RemovePassedGoals` 与 `RemoveInCollisionGoals`，在 action 进行中标记 waypoint 状态。`NavigateThroughPoses` 现通过 blackboard 获取 waypoint 状态（类似 path 与 goal(s)），并组织到 action server 的 feedback 与 result 消息中，向用户暴露 waypoint 执行状态。

`bt_navigator` 节点引入参数 `waypoint_statuses_blackboard_id`，允许用户自定义 blackboard 中 `waypoint_statuses` 的变量名。
在 Behavior Tree XML 中，`RemovePassedGoals` 与 `RemoveInCollisionGoals` 节点必须暴露对应端口，以配合 `waypoint_statuses` 工作流，在因完成移除或因碰撞跳过 waypoint 时管理 waypoint 状态。
这确保 `NavigateThroughPoses` 可通过 blackboard 获取并传播 waypoint 状态。
action 在填充 result 时也会在末尾填充已完成的 waypoint。

`RemovePassedGoals` 与 `RemoveInCollisionGoals` 节点配置示例：

```
<RemovePassedGoals input_goals="{goals}" output_goals="{goals}" radius="0.7" input_waypoint_statuses="{waypoint_statuses}" output_waypoint_statuses="{waypoint_statuses}"/>
<RemoveInCollisionGoals input_goals="{goals}" output_goals="{goals}" cost_threshold="254.0" use_footprint="true" service_name="/global_costmap/get_cost_global_costmap" input_waypoint_statuses="{waypoint_statuses}" output_waypoint_statuses="{waypoint_statuses}" />

```

`waypoint_statuses` 数组长度与原始输入 `goals` 向量一致，每个元素为 `WaypointStatus` 消息。
`RemovePassedGoals` 与 `RemoveInCollisionGoals` 节点从 goals 向量中 prune 无效或已完成的 goal，并更新 `waypoint_statuses` 数组中对应条目。

自定义节点也可访问或修改 `waypoint_statuses` 数组，若在处理多个有序 goal 时使用其他 skip、移除、完成或失败逻辑。使用工具方法 `find_next_matching_goal_in_waypoint_statuses`（来自 nav2_utils）将 goal 映射到状态条目。
修改后的状态应通过输出端口传播给下游节点。

`NavigateThroughPoses` navigator 在 `onLoop` 回调中从 blackboard 获取 `waypoint_statuses` 实例并写入 feedback 消息。
在 `goalCompleted` 回调中，它获取 `waypoint_statuses` 实例，并根据 BT 最终执行状态（`final_bt_status`），将仍为 `PENDING` 的 waypoint 更新为 `COMPLETED`（若 `final_bt_status` 为 `SUCCEEDED`）或 `FAILED`（否则）。

## Groot 2 支持

[PR #5065](https://github.com/ros-navigation/navigation2/pull/5065) 中，BT navigator：`navigate_to_pose` 与 `navigate_through_poses` 现支持使用 Groot 2 对行为树进行 live monitoring 与可视化。还提供 JSON 转换以查看 Blackboard 内容，实现 BT 节点内省。也支持通过新 goal 请求动态切换 bt-xml。

由于对超过 20 个节点的行为树 live monitoring 以及 blackboard 内容可视化是 Groot 2 的 PRO（付费）功能，该特性默认禁用。

> **提示**
>
> 目前存在已知 bug：可视化 blackboard 中的 vector 及相关类型（如 `Goals` 与 `Path`）会导致 Groot 2 崩溃。正在修复中。更新见：[Groot2 issue #55](https://github.com/BehaviorTree/Groot2/issues/55) 与 [BehaviorTree PR #958](https://github.com/BehaviorTree/BehaviorTree.CPP/pull/958)。

## 向后 docking 作为 plugin 参数

[PR #5079](https://github.com/ros-navigation/navigation2/pull/5079) 将布尔参数 `dock_backwards` 从 docking server 移至 dock plugin，作为字符串参数 `dock_direction`。用户可在同一 docking server 中配置不同方向的多个 dock plugin。默认值为 `forward`，也可设为 `backward`。

更多信息见 [Docking Server](https://docs.nav2.org/configuration/packages/configuring-docking-server.html#configuring-docking-server)。

## 新 Position Goal Checker

[PR #5162](https://github.com/ros-navigation/navigation2/pull/5162) 新增 goal checker plugin `PositionGoalChecker`。该 plugin 作为现有 goal checker 的替代，仅关注机器人 pose 的位置分量，忽略朝向。RPP controller 使用它创建 stateful 行为：达到 goal tolerance 后旋转到 heading。

## 无传感器向后 docking

[PR #5153](https://github.com/ros-navigation/navigation2/pull/5153) 更新 docking server，允许在无检测传感器的情况下向后 docking。应配置为以向前方向接近 dock 的 staging pose，传感器覆盖 dock 检测；检测后它将旋转并仅基于初始检测 pose 做 dead reckoning 倒车入 dock。

`SimpleChargingDock` 与 `SimpleNonChargingDock` plugin 新增参数 `reverse_to_dock` 以启用该特性。

默认值：

- false

更多信息见 [Docking Server](https://docs.nav2.org/configuration/packages/configuring-docking-server.html#configuring-docking-server)。

该特性工作 demo：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/jazzy/assets/reverse_to_dock.gif" alt="reverse_to_dock.gif" width="800">

## RegulatedPurePursuit Controller [RPP]：新参数 `stateful`

[PR #5167](https://github.com/ros-navigation/navigation2/pull/5167) 为 regulated pure pursuit controller 新增参数 `stateful`，启用 stateful goal handling 行为。设为 true 时，机器人达到 XY tolerance 后 controller 将保持 goal 状态，随后专注于对齐 goal heading，而不再 revert 到 XY 位置修正。

## Controller Server Frequency 移除动态参数

[PR #5106](https://github.com/ros-navigation/navigation2/pull/5106) 移除 `control_frequency` 作为动态参数。
这样 plugin 可区分哪些参数属于自身而非更大 server，以执行动态重配置。
controller server 会更新该值，但内部 plugin 不会正确更新，故已移除。
若依赖此行为，请提交 issue 并与维护者讨论如何重新添加。

## 默认 bringup 支持 keepout、speed zone 与 route planning

[PR #5125](https://github.com/ros-navigation/navigation2/pull/5125) 在 Gazebo 的 Turtlebot4 仿真 depot 与 warehouse 地图中添加了 keepout zone。

depot 地图的 keepout zone 旨在防止机器人进入货架下方、阻塞楼梯入口，
以及进入周围八个托盘区域，限制从高流量区域进入。

warehouse 地图的 keepout zone 旨在防止机器人规划穿过空闲椅子以及仓库中部高流量区域的路径。

[PR #5146](https://github.com/ros-navigation/navigation2/pull/5146) 在 Gazebo 的 Turtlebot4 仿真 depot 与 warehouse 地图中添加了 speed zone。

depot 地图中，货架区域为最大速度 75% 的 speed zone，托盘周围区域限制为最大速度 50%。

warehouse 地图中，横梁周围与仓库中部限制为最大速度 80%。

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/route_server/assets/depot_graph.png" alt="depot_graph.png" width="800">

keepout zone 以粉色标记，speed zone 以灰色标记，不透明度与速度限制成比例。

[PR #5160](https://github.com/ros-navigation/navigation2/pull/5160) 在 Gazebo 的 Turtlebot4 仿真 warehouse world 中添加了 graph 支持。
用户可可视化 route server 运行并测试 route server 新特性。demo 包含带若干 waypoint 的简单 route 与待跟随 graph。

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/route_server/assets/warehouse_graph.png" alt="warehouse_graph.png" width="800">

warehouse 环境的 route graph RViz 可视化。除标注节点外，所有节点均为双向。speed zone 以不透明度 0.8 的灰色标记，与速度限制一致。
