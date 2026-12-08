# Humble to Iron（从 Humble 到 Iron）

> 原文：[migration/Humble.html](https://docs.nav2.org/migration/Humble.html)

从 ROS 2 Humble 迁移到 Iron 时，Nav2 还引入了许多稳定性改进，此处不再逐一展开。

## New Behavior-Tree Navigator Plugins（新 Behavior-Tree Navigator 插件）

在 [PR 3345](https://github.com/ros-navigation/navigation2/pull/3345) 中，navigator 类型作为插件暴露给用户，可替换或新增 navigator 类型。navigate to pose 与 navigate through poses 的默认行为仍是默认，但现可通过新 action 接口定义定制。这些插件实现 `nav2_core::BehaviorTreeNavigator` 基类，必须处理 action request、feedback 与 completion 消息。behavior tree 由该基类处理，尽可能将通用逻辑抽象 away，以减少用户重复。

编写新 navigator 插件的教程见 [Writing a New Navigator Plugin（编写新 Navigator 插件）](../plugin-tutorials/docs/05_writing_new_navigator_plugin.md)。

## Added Collision Monitor（新增 Collision Monitor）

[PR 2982](https://github.com/ros-navigation/navigation2/pull/2982) 新增独立于 Nav2 栈的安全层，确保机器人控制与近处障碍的碰撞，障碍来自不同传感器（LaserScan、PointCloud、IR、Sonar 等）。详见 [Collision Monitor（碰撞监控）](../configuration-guide/packages/04_configuring-collision-monitor.md)。未包含在 `nav2_bringup` 的默认 bringup 中。

## Removed use_sim_time from yaml（从 yaml 移除 use_sim_time）

[PR #3131](https://github.com/ros-navigation/navigation2/pull/3131) 允许从 launch 文件为多个 node 设置 use_sim_time 参数，而不必在 yaml 中逐个设置。若使用 Nav2 launch 文件，可从 yaml 移除 use_sim_time 参数，并通过 launch 参数设置。

## Run-time Speed up of Smac Planner（Smac Planner 运行时加速）

Smac Planner 框架中 graph 实现的核心数据结构在 [PR 3201](https://github.com/ros-navigation/navigation2/pull/3201) 中换为专用 unordered map 实现。简单请求规划加速约 10%，涉及大量 rehashing 的复杂规划报告最高 30%。

## Recursive Refinement of Smac and Simple Smoothers（Smac 与 Simple Smoother 的递归 refinement）

Simple 与 Smac Planner Smoother 的递归 refinement 次数现暴露在 `refinement_num` 参数下。此前若 `do_refinement = True`，该值硬编码为 `4`。现在默认为 `2`，以减少开箱 over smoothing 导致路径比理想更贴近碰撞；将值改为 `4` 可恢复旧行为。

## Simple Commander Python API（Simple Commander Python API）

[PR 3159](https://github.com/ros-navigation/navigation2/pull/3159) 及后续 PR 在 Python3 simple commander 中加入 Costmap API，以从 Nav2 接收 `OccupancyGrid` 消息并在 Python3 中原生处理，类似 C++ Costmap API。还包括 line iterator 与 collision checking 对象，可在 Python3 中做 footprint 或其他碰撞检测。详见 Simple Commander API。

## Smac Planner Start Pose Included in Path（Smac Planner 路径包含起始位姿）

[PR 3168](https://github.com/ros-navigation/navigation2/pull/3168) 在 backtracing 期间先前被排除的起始位姿现加入 Smac Planner 路径。

## Parameterizable Collision Checking in RPP（RPP 中可参数化的碰撞检测）

[PR 3204](https://github.com/ros-navigation/navigation2/pull/3204) 使 RPP 的碰撞检测可选（默认开启）。

## Expanded Planner Benchmark Tests（扩展 Planner 基准测试）

[PR 3218](https://github.com/ros-navigation/navigation2/pull/3218) 新增 launch 文件与更新脚本，用于对 Nav2 各 planner 执行客观随机规划测试以进行 benchmark 与指标计算。

## Smac Planner Path Tolerances（Smac Planner 路径容差）

[PR 3219](https://github.com/ros-navigation/navigation2/pull/3219) 为 Hybrid-A* 与 State Lattice planner 增加路径容差：若找不到精确路径，可在目标位姿周围可配置容差内返回近似路径。

## costmap_2d_node default constructor（costmap_2d_node 默认构造函数）

[PR #3222](https://github.com/ros-navigation/navigation2/pull/3222) 更改 standalone costmap node 使用的构造函数。新构造函数不在内部设置 name 与 namespace，以便通过 launch 文件设置。

## Feedback for Navigation Failures（导航失败的反馈）

[PR #3146](https://github.com/ros-navigation/navigation2/pull/3146) 更新 global planner：规划失败时抛出异常。这些异常报告给 planner server，后者将 error code 放到 Behavior Tree Navigator 的 blackboard 上，供自主应用中的 contextual error handling 使用。

支持的 error code（必要时还会增加）：Unknown、TF Error、Start or Goal Outside of Map、Start or Goal Occupied、Timeout、No Valid Path Found。

[PR #3248](https://github.com/ros-navigation/navigation2/pull/3248) 更新 compute path through poses action 以报告规划失败。这些异常报告给 planner server，后者将 error code 放到 Behavior Tree Navigator 的 blackboard 上。

支持的 error code：Unknown、TF Error、Start or Goal Outside of Map、Start or Goal Occupied、Timeout、No Valid Path Found、No Waypoints given。

[PR #3227](https://github.com/ros-navigation/navigation2/pull/3227) 更新 controller：失败时抛出异常。这些异常报告给 controller server，后者将 error code 放到 Behavior Tree Navigator 的 blackboard 上。

支持的 error code：Unknown、TF Error、Invalid Path、Patience Exceeded、Failed To Make Progress、No Valid Control。

[PR #3251](https://github.com/ros-navigation/navigation2/pull/3251) 将最高优先级 error code 通过 bt_navigator 传递，并定义 error code 结构。

BT Navigator 新增参数 “error_code_id_names”，在 nav2_params.yaml 中定义要比较的 error code。
“error_code_id_names” 中最低的 error 会在 action request（navigate to pose、navigate through poses、waypoint follower）中返回；code enum 在软件栈越高数值越大——给较低层失败更高优先级。

server 产生的 error code 遵循以下准则。
0 到 9999 的 error code 保留给 nav2，10000–65535 保留给外部 server。
每个 server 有两个 “reserved” error code：0 保留给 NONE，序列中第一个 error code 保留给 UNKNOWN。

当前实现 error code 的 server：

- Controller Server：NONE:0, UNKNOWN:100, server error codes: 101–199
- Planner Server(compute_path_to_pose)：NONE:0, UNKNOWN:201, server error codes: 201–299
- Planner Server(compute_path_through_poses)：NONE:0, UNKNOWN:301, server error codes: 301–399
- Smoother Server：NONE: 0, UNKNOWN: 501, server error codes: 501–599
- Waypoint Follower Server：NONE: 0, UNKNOWN: 601, server error codes: 601–699

该 PR 还更新 waypoint follower server：失败时抛出异常。这些异常报告给 server，后者将 error code 放到 Behavior Tree Navigator 的 blackboard 上。
支持的 error code：Unknown、Task Executor Failed。
更多信息见 [Adding a New Nav2 Task Server（添加新 Nav2 Task Server）](../general-tutorials/docs/19_adding_a_nav2_task_server.md) 与该 PR。

## Costmap Filters（Costmap 过滤器）

Costmap Filter 现可通过调用相应 filter 的 `toggle_filter` service 在运行时启用/禁用（[PR #3229](https://github.com/ros-navigation/navigation2/pull/3229)）。

新增 binary flip filter，例如在敏感区域关闭相机、打开 headlights/leds/其他安全设备，或在机器人进入 mask 标注区域时切换运行模式（[PR #3228](https://github.com/ros-navigation/navigation2/pull/3228)）。

## Savitzky-Golay Smoother（Savitzky-Golay Smoother）

向 smoother server 插件列表新增 Savitzky-Golay smoother 算法。详见 [Savitzky-Golay Smoother](../configuration-guide/packages/24_configuring-savitzky-golay-smoother.md)。

## Changes to Map yaml file path for map_server node in Launch（Launch 中 map_server 节点 map yaml 路径变更）

[PR #3174](https://github.com/ros-navigation/navigation2/pull/3174) 允许从 yaml 文件或使用 launch 配置参数 `map` 设置 map_server 节点的 map yaml 路径，launch 配置参数优先。`yaml_filename` 不再严格要求出现在 `nav2_params.yaml` 中。

## SmootherSelector BT Node（SmootherSelector BT 节点）

[PR #3283](https://github.com/ros-navigation/navigation2/pull/3283) 新增 BT 节点，根据 topic 或默认值设置 smoother。详见 [Simple Smoother](../configuration-guide/packages/25_configuring-simple-smoother.md)。

## Publish Costmap Layers（发布 Costmap Layer）

[PR #3320](https://github.com/ros-navigation/navigation2/pull/3320) 为 nav2_costmap_2d 软件包增加发布各 layer 关联 costmap 数据的能力。

## Give Behavior Server Access to Both Costmaps（Behavior Server 访问双 Costmap）

[PR #3255](https://github.com/ros-navigation/navigation2/pull/3255) 使 behavior 可访问 local 与 global costmap。

要更新 behavior，任何对 global_frame 的引用须更新为 local_frame 参数，
以及 `configuration` 方法，现接收 local 与 global collision checker。
最后，必须 override `getResourceInfo` 以返回 `CostmapInfoType::LOCAL`。其他选项包括 `GLOBAL`（behavior 使用 global costmap 和/或 footprint）
或 `BOTH`（两者都需要）。这样我们只需创建并维护最少量的昂贵资源。

## New Model Predictive Path Integral Controller（新 Model Predictive Path Integral Controller）

新 Nav2 MPPI Controller 是 predictive controller——TEB 与 pure path tracking MPC controller 的继任者——与 Nav2 集成。它用基于采样的方法选择最优轨迹，在 successive iterations 之间优化。包含基于插件的 objective functions，可定制与扩展各种行为与行为属性。

详见 README.md 与 [Model Predictive Path Integral Controller](../configuration-guide/packages/20_configuring-mppic.md)。

## Behavior Tree Uses Error Codes（Behavior Tree 使用 Error Code）

[PR #3324](https://github.com/ros-navigation/navigation2/pull/3324) 新增三个 condition 节点，检查 action BT 节点在 blackboard 上设置的 error code。

`AreErrorCodesPresent` condition 节点允许用户指定 server 的 error code 及要匹配的 error code。
`WouldAControllerRecoveryHelp` 检查 active error code 是否为 UNKNOWN、PATIENCE_EXCEEDED、FAILED_TO_MAKE_PROGRESS 或 NO_VALID_CONTROL。
若匹配，condition 返回 `SUCCESS`。
这些 error code 可能可通过 controller recovery 清除。

`WouldAPlannerRecoveryHelp` 检查 active error code 是否为 UNKNOWN、NO_VALID_CONTROL 或 TIMEOUT。
若匹配，condition 返回 `SUCCESS`。
这些 error code 可能可通过 planner recovery 清除。

`WouldASmootherRecoveryHelp` 检查 active error code 是否为 UNKNOWN、TIMEOUT、FAILED_TO_SMOOTH_PATH 或 SMOOTHED_PATH_IN_COLLISION。
若匹配，condition 返回 `SUCCESS`。
这些 error code 可能可通过 smoother recovery 清除。

## Load, Save and Loop Waypoints from the Nav2 Panel in RViz（从 RViz 的 Nav2 Panel 加载、保存与循环 Waypoint）

[PR #3165](https://github.com/ros-navigation/navigation2/pull/3165) 为 RViz 中的 nav2 panel 提供三项新功能：

- 在 yaml 文件中 load 与 save waypoint 以供 waypoint following（如需要也可存储 initial pose）
- loop 功能以 revisit waypoint
- pause 与 resume 按钮以停止并继续通过 waypoint

Loop 功能不限于 RViz 的 nav2 panel。使用 nav2_waypoint_follower 的用户可通过 FollowWaypoint action 指定 action request 中的期望 loop 次数，最终发送给 nav2_waypoint_follower server。

## DWB Forward vs Reverse Pruning（DWB 前进与后退 Pruning）

[PR #3374](https://github.com/ros-navigation/navigation2/pull/3374) 在 DWB controller 中新增 `forward_prune_distance` 参数。它替代 `prune_distance` 用于前进路径缩短，通过 `shorten_transformed_plan` boolean 参数启用。该变更允许前进与后退路径 shortening 使用不同值。

## More stable regulation on curves for long lookahead distances（长 lookahead 距离下曲线更稳定 regulation）

[PR #3414](https://github.com/ros-navigation/navigation2/pull/3414) 为 RPP controller 新增 `use_fixed_curvature_lookahead` 参数。这使曲线减速不依赖瞬时 lookahead point，而依赖参数 `curvature_lookahead_dist` 设置的固定距离。

## Publish Collision Monitor State（发布 Collision Monitor 状态）

[PR #3504](https://github.com/ros-navigation/navigation2/pull/3504) 为 Collision Monitor 新增 `state_topic` 参数。若指定，该可选参数启用 state topic publisher。topic 报告当前激活的 polygon action 类型与名称。

## Renamed ROS-parameter in Collision Monitor（Collision Monitor 中 ROS 参数重命名）

[PR #3513](https://github.com/ros-navigation/navigation2/pull/3513) 将 `max_points` 参数重命名为 `min_points` 并改变含义。此前 `max_points` 表示区域内仍不触发 action 的最大点数；`min_points` 是开始触发 action 的最小点数。换言之，`min_points` 应调整为 `max_points + 1`。

## New safety behavior model “limit” in Collision Monitor（Collision Monitor 中新安全行为模型 “limit”）

[PR #3519](https://github.com/ros-navigation/navigation2/pull/3519) 新增 collision monitor 行为模型 `limit`：若给定 shape 内有足够点数，将最大线速度与角速度限制为特定值（`linear_limit` 与 `angular_limit`）。

## Velocity smoother applies deceleration when timeout（Velocity smoother 在 timeout 时 deceleration）

[PR #3512](https://github.com/ros-navigation/navigation2/pull/3512) 使 VelocitySmoother 在 input command timeout 时应用 deceleration。

## PoseProgressChecker plugin（PoseProgressChecker 插件）

[PR #3530](https://github.com/ros-navigation/navigation2/pull/3530) 新增 `nav2_controller::PoseProgressChecker` 插件。它在 `SimpleProgressChecker` 行为基础上新增参数 `required_movement_angle`，允许插件在无平移运动时，只要 `movement_time_allowance` 内有超过 `required_movement_angle` 的旋转运动，仍视为有 progress。

## Allow multiple goal checkers and change parameter progress_checker_plugin(s) name and type（允许多个 goal checker 并变更 progress_checker 参数名与类型）

[PR #3555](https://github.com/ros-navigation/navigation2/pull/3555) 以与 goal checker、controller 插件相同的方式初始化 progress checker 插件：现为 string 列表，从 `progress_checker_plugin` 重命名为 `progress_checker_plugins`，类型从 `string` 改为 `vector<string>`。这允许初始化多个 progress checker，并从 `FollowPath` action 新增的 `progress_checker_id` 字段中选择。
> **警告**
>
> 这是 breaking change，配置文件需要更新。

## IsBatteryChargingCondition BT Node（IsBatteryChargingCondition BT 节点）

[PR #3553](https://github.com/ros-navigation/navigation2/pull/3553) 新增 BT 节点以检查电池是否在充电。详见 [Behavior Tree XML Nodes](../configuration-guide/packages/03_configuring-bt-xml.md) 中的 IsBatteryCharging 说明。

## Behavior Server Error Codes（Behavior Server Error Code）

[PR #3569](https://github.com/ros-navigation/navigation2/pull/3539) 更新 behavior server 插件，失败时提供 error code。

- Spin：NONE: 0, UNKNOWN: 701, server error codes: 701–709
- BackUp：NONE: 0, UNKNOWN: 801, server error codes: 710–719
- DriveOnHeading：NONE: 0, UNKNOWN: 901, server error codes: 720–729
- AssistedTeleop：NONE: 0, UNKNOWN: 1001, server error codes: 730–739

## New Denoise Costmap Layer Plugin（新 Denoise Costmap Layer 插件）

[PR #2567](https://github.com/ros-navigation/navigation2/pull/2567) 新增用于过滤 costmap 噪声的插件。

由于 `Voxel Layer` 或 `Obstacle Layer` 测量误差，[costmap](../configuration-guide/packages/06_configuring-costmaps.md) 上可能出现 salt and pepper 噪声。该噪声产生 false obstacle，阻止机器人在地图上找到最优路径。
新 `Denoise Layer` 插件用于过滤噪声导致的 standalone obstacle 或小型障碍组。该插件允许添加 layer 以过滤 local 或 global costmap。
有关 `Denoise Layer` 插件及其工作原理的更多信息见[此处](../general-tutorials/docs/20_filtering_of_noise-induced_obstacles.md)。

## SmacPlannerHybrid viz_expansions parameter（SmacPlannerHybrid viz_expansions 参数）

[PR #3577](https://github.com/ros-navigation/navigation2/pull/3577) 新增用于 debug 可视化 SmacPlannerHybrid expansions 的参数。

---

[← Galactic → Humble](04_galactic.md) | [迁移指南目录](index.md) | [Iron → Jazzy →](06_iron.md)
