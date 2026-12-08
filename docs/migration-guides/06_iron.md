# Iron to Jazzy（从 Iron 到 Jazzy）

> 原文：[migration/Iron.html](https://docs.nav2.org/migration/Iron.html)

从 ROS 2 Iron 迁移到 Jazzy 时，Nav2 还加入了多项稳定性改进，本文不再逐一说明。

## BehaviorTree.CPP 升级至 4.5+ 版本

由于我们从 3.8 迁移到了 4.5，用户必须相应地升级 XML 和源代码。

可参考[此页面](https://www.behaviortree.dev/docs/migration)了解更多细节，主要变更包括：

- XML 必须修改。[此 Python 脚本](https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/convert_v3_to_v4.py)可协助转换。
- SubTree 语法已变更，改为采用 SubTreePlus 的语法。
- 若你创建了自定义 ControlNode 或 DecoratorNode，必须处理子节点返回 `BT::NodeStatus::SKIPPED` 的情况。

## 为命令新增 TwistStamped 选项

所有 `cmd_vel` 及相关 topic 的发布者与订阅者均新增了参数 `enable_stamped_cmd_vel`。这使你可以将 Twist 消息改为发布和订阅 TwistStamped 消息，从而携带设定命令的 frame 与时间戳信息。目前默认值为 `false`，以保持现有行为不变；但计划与 Gazebo、ROS 2 Control 及相关项目一致，将 `TwistStamped` 设为默认行为。

## 在 Collision Monitor 中新增 VelocityPolygon

[PR #3708](https://github.com/ros-navigation/navigation2/pull/3708) 在 Collision Monitor 中新增了 `VelocityPolygon` 类型。用户可配置多个 polygon 以覆盖机器人速度限制范围，例如为旋转、前进或后退分别配置不同 polygon。Collision Monitor 会将机器人速度与各子 polygon 对比，以确定用于碰撞检测的合适 polygon。教程见 [Configuring Collision Monitor with VelocityPolygon](https://docs.nav2.org/tutorials/docs/using_collision_monitor.html#collision-monitor-tutorial) 章节。

## Collision Monitor 中 polygon 点参数格式变更

[PR #4020](https://github.com/ros-navigation/navigation2/pull/4020) 将 Polygon 点参数格式从 `vector<double>` 改为 `string`，使 Collision Monitor 与 Costmap_2D 的 polygon 描述更统一。
现在可在字符串中定义 polygon 点，结构类似 `vector<vector<double>>`，例如 `"[[p1.x, p1.y], [p2.x, p2.y], [p3.x, p3.y],...]"`，至少需描述 4 个点。正方形 polygon 示例如下：

```
PolygonFront:
  type: "polygon"
  points: "[[0.3, 0.3], [0.3, -0.3], [0.0, -0.3], [0.0, 0.3]]"
  action_type: "none"
  min_points: 4
  visualize: True
  polygon_pub_topic: "polygon_front"

```

## 引入软实时 Action Server

[PR #3914](https://github.com/ros-navigation/navigation2/pull/3914) 为 controller server 增加了软实时优先级，以更好地保障时间敏感代码段的资源。Simple Action Server 现通过 Controller Server 的参数 `use_realtime_priority` 暴露 `realtime` 输入字段，可将 controller 执行线程优先级设为高于系统其余部分，以满足调度 deadline。要使用此功能，需在 `/etc/security/limits.conf` 中设置以下内容，以授予用户空间提升优先级的权限。目前仅在 Controller Server 中启用（其执行线程对调度优先级敏感），若将来有必要，也可为其他线程设置。

```
<username> soft rtprio 99
<username> hard rtprio 99

```

Collision Monitor 与 Velocity Smoothers 也新增了 `use_realtime_priority`！

## `opennav_coverage` 项目

新的 metapackage 位于：[https://github.com/open-navigation/opennav_coverage](https://github.com/open-navigation/opennav_coverage)，包含完整的 coverage navigator 插件、BT 节点、行为树 demo，以及基于 `Fields2Cover` 的 coverage planning server。详见该项目。其长期目标是并入 `Nav2`，但在 Fields2Cover 仍缺少若干功能之前，尚无法集成到主项目以满足用户对 coverage planning 系统的预期。

若希望 coverage planning 直接进入 Nav2，欢迎为[此处列出的待实现功能](https://github.com/Fields2Cover/Fields2Cover/issues/73)贡献代码。

## `opennav_docking` 项目

新的 metapackage 位于：[https://github.com/open-navigation/opennav_docking](https://github.com/open-navigation/opennav_docking)，包含完整的自动充电 dock 框架、BT 节点、插件与 demo。
它支持任意类型机器人对接任意类型充电 dock，方式可重复且通用。
即将直接集成进 Nav2（2024 年 6 月更新：已在 Nav2 栈内以 `nav2_docking` 形式提供！）

使用教程见 [Using Docking Server](https://docs.nav2.org/tutorials/docs/using_docking.html#docking-tutorial)。感谢 NVIDIA 赞助该包！

## 引入新的多机器人 Bringup Launch

[PR #3572](https://github.com/ros-navigation/navigation2/pull/3572) 为仿真引入了新的 tb3 多机器人 bringup 方式，名为 `cloned_tb3_simulation_launch.py`。`cloned_tb3_simulation_launch.py` 可使用 `nav2_multirobot_param_all.yaml` 中描述的相同参数启动多个机器人，各机器人通过 Launch 参数指定的 namespace 分隔。
原先使用的 `multi_tb3_simulation_launch.py` 已替换为 `unique_tb3_simulation_launch.py`，支持多个独立机器人实例，并使用 `nav2_multirobot_params_<N>.yaml` 配置文件。

## Voxel 与 Obstacle Layer 的新选项

[PR #3612](https://github.com/ros-navigation/navigation2/pull/3612) 为 Voxel 与 Obstacle Layer 的 `combination_method` 参数新增 `MaxWithoutUnknownOverwrite` 选项。这可确保静态地图为信息主导来源，
并轻松防止机器人进入静态地图中不存在的区域。

## use_interpolation RPP 参数已弃用

经众多用户测试后，我们已弃用 `use_interpolation` 参数，现始终默认开启且无法关闭。它在所有情况下都能改善速度平滑性与整体跟踪质量。

## MPPI Goal Critic 变更

MPPI Goal critic 的公式已调整，以便在接近目标时更好保持速度，而非过早大幅减速。同时可更自然地通过 weight 调节减速程度。此变更要求将 `threshold_to_consider` 设为与 prediction horizon 相同（例如 samples * dt * max speed），goal critic 与 path follower critic 均需如此，以便二者良好交接而不产生减速冲突。

## MPPI Path Angle Critic 变更

MPPI 的 Path Angle critic 现新增 `mode` 设置，可根据机器人期望行为调整表现。此前它会惩罚与机器人前向朝向偏差较大的路径朝向，使机器人转向路径急弯，这仍是默认行为（`mode: 0`），但现也支持其他模式。

`mode: 1` 按前向朝向或反向（用于倒车）惩罚路径相对方向，允许对称机器人在单向不优时实现真正的双向运动。它仅根据路径相对机器人的点来决定激励方向。

`mode: 2` 则在 Smac Planners 或 Smoother server 给出可行路径时使用路径朝向。这样将遵循全局规划朝向，而非仅基于路径相对点。对非圆形机器人在高度受限、转向机会有限的环境中很有用，此时必须遵循全局路径朝向才能达到所需最终朝向。

## MPPI 路径方向性处理变更

MPPI 的 Path Align Critic 与 Path Handler 现可选择利用路径朝向信息，使 controller 仅在可行 planner 请求时改变方向。当 `enforce_path_inversion` 为 `true` 时，path handler 会将路径裁剪到首次方向变化处，强制 controller 规划到 inversion 点，进入容差后再设置路径其余部分。Path Align critic 还包含参数 `use_path_orientations`，可与之配合，激励对齐含朝向信息的路径，以更好实现请求的路径 inversion，并在未请求时不执行 inversion。

完整信息见 MPPI 配置指南。

## 新增 MPPI Cost Critic

与 `ObstacleCritic` 类似，`CostCritic` 是另一种避障 critic 备选，若 `ObstacleCritic` 效果不佳可尝试使用。
该 critic 使用 costmap 中 inflation 后的 cost 评分，而非像 `ObstaclesCritic` 那样基于与障碍物的距离。
更多信息见配置指南。

## MPPI 加速

Jazzy 新特性：经过数周优化，MPPI 速度提升 45%。

## 错误码枚举位置变更

[PR #3693](https://github.com/ros-navigation/navigation2/pull/3693) 将枚举码从 goal 移至 result 部分。

## 参数文件中的 substitution

已启用参数文件中的 substitution。例如可写：

```
bt_navigator:
  ros__parameters:
    default_nav_to_pose_bt_xml: $(find-pkg-share my_package)/behavior_tree/my_nav_to_pose_bt.xml

```

substitution 语法详见[此处](https://docs.ros.org/en/rolling/How-To-Guides/Launch-files-migration-guide.html#substitutions)。

## 允许 Behavior Server 插件访问 Action Result

[PR #3704](https://github.com/ros-navigation/navigation2/pull/3704) 允许 behavior server 插件访问并修改 action result。

## Smac Planner Debug 参数名变更

Hybrid-A* 中 `debug_visualizations` 取代 `viz_expansions` 参数，以反映现也发布 footprint debug 信息。

## Smac Planner 接近目标时的 shortcut 解决方案

PR #3962 在 Humble 的 `analytic_expansion_max_length` 基础上新增 `analytic_expansion_max_cost` 与 `analytic_expansion_max_cost_override`，进一步限制目标附近、靠近障碍物时路径可能被 shortcut 的情况。
它使用最大 cost 参数（默认 `200`）判断 expansion 是否比用户期望更接近障碍物。若 expansion 极度接近目标，且 `analytic_expansion_max_cost_override` 为 `false`，则可覆盖该约束以找到可行路径。
该 PR 还引入额外 analytic expansion 评分逻辑与边界情况处理，通过类似 heuristic 函数改善路径质量。

## 新增 GPS Waypoint Follower Server

[PR #2814](https://github.com/ros-navigation/navigation2/pull/2814) 在 `nav2_waypoint_follower` 中新增 `follow_gps_waypoints` action server。该 server 接受 GPS 目标而非笛卡尔目标，并提供 `nav2_waypoint_follower` 的全部其他功能。[navigation2_tutorials 的 PR #70](https://github.com/ros-navigation/navigation2_tutorials/pull/70) 也新增了演示教程，可在本站 General Tutorials 目录中找到。

## Smac Planner Hybrid-A* 新特性

新增 `allow_primitive_interpolation`（允许搜索集中更多 primitive）、`use_quadratic_cost_penalty`（影响 traversal 与 heuristic 中 cost penalty 阶数）、`downsample_obstacle_heuristic`（可选不对 obstacle heuristic 的 costmap 降采样）。默认行为不变。若要使用这些新特性，请查阅 Smac Planner Hybrid-A* 配置指南。

## nav2_collision_monitor 新节点：Collision Detector

[PR #3500](https://github.com/ros-navigation/navigation2/pull/3500) 在 nav2_collision_monitor 中引入新节点 Collision Detector。
其工作方式类似 Collision Monitor，但不影响机器人速度。它仅通过 `collision_detector_state` topic 消息通知：配置源的数据是否在配置 polygon 内被检测到，供外部模块使用（例如碰撞时切换 LED 或声音报警）。

## Collision Monitor/Detector 中动态启用/禁用 sources/polygons

[PR #3825](https://github.com/ros-navigation/navigation2/pull/3825) 新增了在 Collision Monitor/Detector 中动态启用/禁用 sources 与 polygons 的能力。

## 暴露 action server 的 result timeout

[PR #3787](https://github.com/ros-navigation/navigation2/pull/3787) 在所有含 action server 的节点中暴露了 action server result 的 timeout。
这是因为 rcl 的 [PR #1012](https://github.com/ros2/rcl/pull/1012) 引入变更：若 result 未在 10 秒内产生，action server 将丢弃 goal handle，而此前默认 timeout 为 15 分钟。由于 Nav2 中部分 action 可能超过 10 秒，用户现可通过 `action_server_result_timeout` 设置该值：`bt_navigators` 与 `waypoint_follower` 默认 15 分钟，其余节点默认 10 秒。

## RewrittenYaml 可向 YAML 添加新参数

Nav2 launch 脚本中广泛使用的 `RewrittenYaml` 现不仅可对 YAML 中已有 ROS 参数做 substitution，还可添加 YAML 中原本不存在的参数。当然，这些参数必须在目标 ROS 节点中声明，否则运行时不会生效。此类参数应以绝对路径、点分隔表达。例如，对 `FollowPath` 节点的 `prune_distance` 重写，在 `RewrittenYaml()` 的 `param_rewrites` 字典中应写为 `'controller_server.ros__parameters.FollowPath.prune_distance': '1.0'`。
该变更在 [PR #3785](https://github.com/ros-navigation/navigation2/pull/3785) 中引入。

## Simple Commander API 支持多机器人 Namespace

Simple Navigator API 现通过在构造函数中暴露 `namespace` 字段支持多机器人 namespace，可指定机器人或系统的 Nav2 栈 namespace。详见[此 PR](https://github.com/ros-navigation/navigation2/pull/3803/files)。

## wait_action 节点中 duration 类型变更

[PR #3871](https://github.com/ros-navigation/navigation2/pull/3871) 将 wait_action 节点中 duration 变量类型从 int 改为 double，允许 wait_action 使用浮点值。

## 所需 transform 不可用时 costmap 激活失败

[PR #3866](https://github.com/ros-navigation/navigation2/pull/3866) 为 costmap 新增参数 `initial_transform_timeout`。若在该 timeout 内无法获得从 robot base frame 到 global frame 的变换，costmap 激活将失败。

## Subtree 获取共享资源

[PR #3911](https://github.com/ros-navigation/navigation2/pull/3911) 使 BT.CPP 中所有 subtree 与主树共享相同资源（node、shared timeouts 等）。

## Collision Monitor：基于 `source_timeout` 的 watchdog 机制，默认阻塞行为

[PR #3880](https://github.com/ros-navigation/navigation2/pull/3880) 新增 watchdog：若 source 数据尚未发布、在 `source_timeout` 内未收到新数据，或无法将数据变换到 base frame，则停止机器人。`source_timeout` 可按 source 设置：若某 source 未设置 `source_timeout`，则使用节点级 `source_timeout`。

此外，可通过设置 `source_timeout: 0.0` 禁用该 watchdog。

## BtActionServer：使用原生库 haltTree()

[PR #3950](https://github.com/ros-navigation/navigation2/pull/3950) 将 BehaviorTreeEngine::haltAllActions 用于 halt BT 节点的方法改为 bt.cpp 原生方法 `haltTree()`。

此前 action 结束时仅 halt 活跃 BT 节点。变更后，所有 BT 节点的 `halt()` 都会被调用，便于在 `halt()` 中执行清理（例如离开时关灯）。

同时更新 `nav2_behavior_tree::BtActionServer::haltTree()` 使用相同方式。nav2 内部未使用，但对外部用户（例如需要在 preemption 时 halt 树）很有用。

## 两个 BT 节点移除 Global Frame

`RemovePassedGoals` 与 `GoalReached` BT 节点已移除 Global Frame，改为使用 goal header 的 `frame_id` 进行变换。

## 引入 `CostmapUpdate.msg`

[PR #3965](https://github.com/ros-navigation/navigation2/pull/3965) 引入新消息类型 `CostmapUpdate.msg`，为 `Costmap.msg` 的更新消息。现在不必像 `Costmap.msg` 那样每次发送完整 costmap，`CostmapUpdate.msg` 仅包含自上次更新以来变化的区域。`Costmap.msg` 仅在开始时发送一次，随后发送 `CostmapUpdate.msg`。设计思路类似 `OccupancyGrid.msg` 与 `OccupancyGridUpdate.msg`。

要启用此特性，需将 Costmap2D ROS 参数 `always_send_full_costmap` 设为 `false`。

订阅 `Costmap.msg` 与 `CostmapUpdate.msg` 建议使用 `CostmapSubscriber` 类。

## 全栈使用 Node Clock

栈中不再包含 wall timer 或 wall rate，现使用 node clock。当 `use_sim_time` 为 true 时，仿真使用 ROS Time；否则使用 steady clock。

## 新 Graceful Motion Controller

[PR #4021](https://github.com/ros-navigation/navigation2/pull/4021) 为差速机器人引入基于 pose-following 运动学控制律的新 controller，生成平滑舒适轨迹。

更多信息见 [Graceful Controller](https://docs.nav2.org/configuration/packages/configuring-graceful-motion-controller.html#configuring-graceful-motion-controller)。

## BT Navigator 中 Plugin Libraries 仅包含自定义节点

Jazzy 新特性：`plugin_lib_names` 参数会隐式自动包含所有 Nav2 BT 节点。现仅需指定额外用户生成的 BT 插件。

## 用于选择 Planner、Controller、Goal Checker、Progress Checker 与 Smoother 的新 RViz 插件

[PR #4091](https://github.com/ros-navigation/navigation2/pull/4091) 新增 RViz 插件，可动态选择 planner、controller、goal checker、progress checker 与 smoother。

该插件主要便于开发者在部署到目标应用前，轻松集成测试配置。

为支持上述组件的动态选择，使用了各组件对应的 BT selector 节点，并更新了所有相关 BT 节点。

插件工作 demo 如下：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/iron/assets/selector_plugin_demo.gif" alt="selector_plugin_demo.gif" width="800">

GIF 中可见两个 controller_id：FollowPath 与 HighSpeedFollowPath。默认使用行为树中定义的 controller。

此处 FollowPath 为默认 controller_id。两者区别在于 HighSpeedFollowPath 的 max velocity 更高，GIF 中差异明显。

> **注意**
>
> 若某 server 不可用，则该组件的下拉列表将为空。

## RPP 新增可选 `interpolate_curvature_after_goal` 行为，并修复 `use_rotate_to_heading` 与 `allow_reversing` 冲突

[PR #4140](https://github.com/ros-navigation/navigation2/pull/4140) 新增可选参数 `interpolate_curvature_after_goal`（默认 `false`），在目标后插值 carrot 以保持恒定 curvature lookahead 距离，避免路径末端生成角速度时的不稳定。用于线速度计算的 carrot 保持不变。

插值基于路径最后两个 pose 构成向量的朝向。因此当 `interpolate_curvature_after_goal` 为 `true` 时，长度为 1 的路径会被拒绝。仅可在 `use_fixed_curvature_lookahead: true` 时使用。

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/iron/assets/rpp_goal_lookahead_interpolate.gif" alt="rpp_goal_lookahead_interpolate.gif" width="800">

此外，修复了 `use_rotate_to_heading` 与 `allow_reversing` 的冲突，现 `use_rotate_to_heading` 可在后退时使用。

## GlobalPlanner 的 Cancel Checker 接口

[PR #4148](https://github.com/ros-navigation/navigation2/pull/4148) 为 `GlobalPlanner` 引入新接口，允许取消当前规划任务。
此前 planner 在 goal 取消后仍会继续规划，现在可检查并停止。
`GlobalPlanner::createPlan` 新接口：

```
virtual nav_msgs::msg::Path createPlan(
  const geometry_msgs::msg::PoseStamped & start,
  const geometry_msgs::msg::PoseStamped & goal,
  std::function<bool()> cancel_checker)

```

栈中所有 planner 均已实现，可参考 `cancel_checker` 用法（直接调用 `cancel_checker()`）。
Smac 与 Theta* planner 新增参数 `terminal_checking_interval`，表示 cancel 或 timeout 检查频率（以迭代次数计）。

## 新 BtActionServer/BtNavigator 参数

[PR #4209](https://github.com/ros-navigation/navigation2/pull/4209) 引入新布尔参数 `always_reload_bt_xml`，可始终重新加载请求的行为树 XML，而不论当前活跃 XML 为何。这样可在 action server 持续运行时修改/开发 XML。

## 新 collision monitor 参数

[PR #4207](https://github.com/ros-navigation/navigation2/pull/4207) 引入新布尔参数 `polygon_subscribe_transient_local`（默认 false），用于设置 polygon topic 或 footprint topic 订阅的 QoS durability。

## Controller 的新 graceful cancellation API

[PR #4136](https://github.com/ros-navigation/navigation2/pull/4136) 为 controller 引入 graceful cancellation API。此前 goal 取消时 controller 会立即停止机器人；该 API 允许更平滑地停止。新 API 已在 `RegulatedPurePursuitController` 中通过参数 `cancel_deceleration` 实现：goal 取消时使用恒定减速度，并继续跟踪路径直至停止，而非立即停止。有加速度限制的 controller 均应添加此 API。

## 使用双冒号（::）标准化插件命名

[PR #4220](https://github.com/ros-planning/navigation2/pull/4220) 将 Navigation2 包内插件命名统一为双冒号（::），取代此前斜杠（/）与双冒号混用。受影响插件包括：

- Behavior Server：`nav2_behaviors::Spin`、`nav2_behaviors::BackUp`、`nav2_behaviors::DriveOnHeading`、`nav2_behaviors::Wait`、`nav2_behaviors::AssistedTeleop`
- Planner Server：`nav2_navfn_planner::NavfnPlanner`、`nav2_smac_planner::SmacPlanner2D`、`nav2_smac_planner::SmacPlannerHybrid`、`nav2_theta_star_planner::ThetaStarPlanner`
- Controller Server：`nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController`、`nav2_dwb_controller::DWBLocalPlanner`
- BT Navigator：`nav2_bt_navigator::NavigateToPoseNavigator`、`nav2_bt_navigator::NavigateThroughPosesNavigator`

## Collision monitor：circle 类型 polygon 的动态 radius

[PR #4226](https://github.com/ros-navigation/navigation2/pull/4226) 为 circle 类型 polygon 引入参数 `<polygon_name>.polygon_sub_topic` 的用法。若未设置 `<polygon_name>.radius`，collision monitor 节点将订阅 topic `<polygon_name>.polygon_sub_topic`（订阅类型为 `std_msgs/msg/Float32`），circle polygon 的当前 radius 将根据 topic 消息更新。

## Static Layer：新参数 `footprint_clearing_enabled`

[PR #4282](https://github.com/ros-navigation/navigation2/pull/4282) 为 static layer 引入 `footprint_clearing_enabled` 参数。其行为类似 obstacle 与 voxel layer 中的同名参数。设为 `true` 时，static layer 会清除 robot footprint 内的 costmap cell。默认为 `false` 以保持原有行为。

## Lifecycle Node：新增 bond_heartbeat_period 参数（并可禁用 bond 机制）

[PR #4342](https://github.com/ros-navigation/navigation2/pull/4342) 为 lifecycle 节点新增 `bond_heartbeat_period`，可自定义 bond 机制在 `/bond` topic 上的发布周期。默认 0.1s。若小于等于 0.0 则禁用。

## Rotation Shim Controller：新参数 `rotate_to_goal_heading`

[PR #4332](https://github.com/ros-navigation/navigation2/pull/4332) 为 rotation shim controller 引入 `rotate_to_goal_heading`。它允许 rotation shim controller 在达到 XY goal tolerance 后重新接管，向 goal heading 做干净旋转。部分 controller 内部已实现，但对其他 controller 这是有用选项。

## MPPI Controller：新增加速度约束

[PR #4352](https://github.com/ros-navigation/navigation2/pull/4352) 为 MPPI controller 新增 `ax_max`、`ax_min`、`ay_max`、`az_max` 参数，使 MPPI 在指定加速度约束内生成本地轨迹。

## RegulatedPurePursuit Controller [RPP]：新参数 `use_cancel_deceleration`

[PR #4441](https://github.com/ros-navigation/navigation2/pull/4441) 为 regulated pure pursuit controller 新增参数 `use_cancel_deceleration`，使 controller 在 goal 取消时使用恒定减速度平滑停止，而非立即停止。

## Clear Costmap Around Passed Pose

[PR #5309](https://github.com/ros-navigation/navigation2/pull/5309) 在 nav2_costmap_2d 包中新增 service，用于清除传入 pose 周围的 costmap。

nav2_behavior_tree 包的 clear costmap 插件中也新增了对应 service client。

这在 planner 因 goal 处过时的 costmap 数据（超出 obstacle/raytrace 范围，常由已移走的动态障碍物造成）而失败时特别有用。无需像 recovery behavior 那样清除整个 costmap，该特性支持定向清除，保留有用地图数据。

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/iron/assets/ClearCostmapGoalPose.gif" alt="ClearCostmapGoalPose.gif" width="800">

RViz 可视化展示了在目标位置清除过时 cost 的示例；此前会导致 SMAC planner 等规划失败。

以下示例展示在 behavior tree 中使用 ClearCostmapAroundPose：当 planner 无法计算路径时，清除 goal pose 周围的 costmap。

```
<RateController hz="1.0">
  <RecoveryNode number_of_retries="1" name="ComputePathToPose">
      <ComputePathToPose goal="{goal}" path="{path}" planner_id="{selected_planner}" error_code_id="{compute_path_error_code}" error_msg="{compute_path_error_msg}"/>
      <ClearCostmapAroundPose name="ClearCostmapAroundPose-Context" service_name="global_costmap/clear_around_pose_global_costmap" pose="{goal}" reset_distance="5.0"/>
  </RecoveryNode>
</RateController>

```
