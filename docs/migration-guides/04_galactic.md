# Galactic to Humble（从 Galactic 到 Humble）

> 原文：[migration/Galactic.html](https://docs.nav2.org/migration/Galactic.html)

从 ROS 2 Galactic 迁移到 Humble 时，Nav2 还引入了许多稳定性改进，此处不再逐一展开。

## Major improvements to Smac Planners（Smac Planner 重大改进）

Smac Planner 的 2D 与 Hybrid-A* 实现均显著改进，路径更好、更快、质量更高。

- 碰撞检测更快拒绝碰撞，更少查询 costmap 坐标
- 零拷贝碰撞检测对象
- 预计算碰撞检测 footprint 朝向，运行时无需三角函数
- 仅当机器人在 possibly inscribed 区域时才检查完整 SE2 footprint
- 计算 possibly inscribed 区域，即 footprint 某部分可能与边界碰撞的代价阈值；否则检查中心代价，因承诺不处于潜在碰撞状态
- Hybrid-A* planner 重命名为 SmacPlannerHybrid
- 离线预计算 Reedshepp 与 Dubin 路径，运行时仅为查表
- 用新的 obstacle heuristic 替代 wavefront heuristic。它用 Differential A* 搜索计算 Dijkstra 路径，考虑 8 连通空间及位置代价权重，将启发引导至通道中央。还对 costmap 下采样，可将扩展数减少 75%，启发误差最多为不到一个 cell 距离的部分分数
- 改进解析扩展算法，尽可能消除路径末端环路
- 改进解析扩展，提供最大路径长度以防止贴近障碍 skirting
- 2D A* 旅行代价与启发改进，加快规划并显著提高路径质量
- 用定制 gradient descent 实现替换 smoother
- 将 planner 公共工具抽象到 utils 文件
- 调优 cost functions
- 用动态规划预计算 obstacle heuristic，仅扩展最少节点数
- 缓存启发设置，目标不变时以缓存 obstacle heuristic 值实现 25Hz 规划
- 利用 dubin 与 reeds-shepp 空间对称性，缓存大小减 50%，增大启发查表窗口
- 预计算所有朝向 bin 的 primitives
- SmacPlanner2D 参数现均可重配置
- Hybrid-A* 与 State Lattice planner 现均为完全可采纳（admissible）
- Hybrid-A* 与 State Lattice 重新加入路径 smoothing 参数化
- smoother 现支持运动学可行边界条件
- State Lattice 支持原地转向 primitive 类型
- 加入 retrospective penalty 以加速 planner，优先较晚搜索分支而非较早分支（在绝大多数情况下较早分支几乎不可能改进路径）

这些改进的 tl;dr：

- 规划速度约为之前的 2–3 倍，几乎所有情况均低于 200ms，与 NavFn、Global Planner 一样快（且现运动学可行）。典型规划时间低于 100ms，甚至未使用缓存或下采样
- 路径质量显著提高：改进 smoother 与新启发隐式将机器人导向通道中央，尽可能远离障碍
- 使用缓存或 downsampler 参数化，几乎任何规模空间均可轻松实现低于 50ms 的路径规划
- smoother 现可做更多 refinement，并可在倒车时创建运动学可行边界条件

还增加了 `analytic_expansion_max_length` 参数以限制解析扩展潜在长度。若过长则拒绝该扩展，防止不安全地 shortcut 到离目标较远的高代价区域；让搜索先接近目标，再由解析扩展“带回家”。该值不应小于所用最小转弯半径的 4–5 倍，否则规划时间会开始飙升。

此外，travel cost 与 heuristic cost 计算已更新，若你已有配置，需重新调 penalty functions。算法默认值也已相应重调，以保持与之前类似的开箱行为（可作为参考）。

## Simple (Python) Commander（Simple（Python）Commander）

[此 PR 2411](https://github.com/ros-navigation/navigation2/pull/2411) 向 Nav2 引入新软件包 `nav2_simple_commander`。它是对象 `BasicNavigator` 中的一组函数，可用于在 Python3 中构建 Nav2 驱动的自主任务，而无需关心 Nav2、ROS 2 或 Action server 细节。它提供简单 API，接受常见类型（主要是 `PoseStamped`），并在底层处理所有实现细节。例如，以下是用该 API 的简单导航任务：

```
def main():
    rclpy.init()
    navigator = BasicNavigator()

    # Set our demo's initial pose
    initial_pose = PoseStamped()
    ... populate pose ...
    navigator.setInitialPose(initial_pose)

    # Wait for navigation to fully activate
    navigator.waitUntilNav2Active()

    # Go to our demos first goal pose
    goal_pose = PoseStamped()
    ... populate pose ...
    navigator.goToPose(goal_pose)

    while not navigator.isTaskComplete():
        feedback = navigator.getFeedback()
        ... do something with feedback ...

        # Basic navigation timeout
        if Duration.from_msg(feedback.navigation_time) > Duration(seconds=600.0):
            navigator.cancelNav()

    result = navigator.getResult()
    if result == TaskResult.SUCCEEDED:
        print('Goal succeeded!')
    elif result == TaskResult.CANCELED:
        print('Goal was canceled!')
    elif result == TaskResult.FAILED:
        print('Goal failed!')

```

[完整 API 见软件包 README](https://github.com/ros-navigation/navigation2/tree/main/nav2_simple_commander)。上述链接的软件包源码中还有若干注释完善的示例与 demo。

## Reduce Nodes and Executors（减少 Node 与 Executor）

为使 nav2 更好利用 ROS 2，需要 minimize nav2 中的 node 与 executor 数量，以提升性能。

该功能在 [ticket #816](https://github.com/ros-navigation/navigation2/issues/816) 讨论，并在以下 PR 中实现：

- 移除 `class WaypointFollower` 中的 `client_node_`：[PR2441](https://github.com/ros-navigation/navigation2/pull/2441)
- 移除 `class MapSaver` 中的 `rclcpp_node_`：[PR2454](https://github.com/ros-navigation/navigation2/pull/2454)
- 移除 `class LifecycleManager` 中的 `bond_client_node_`：[PR2456](https://github.com/ros-navigation/navigation2/pull/2456)
- 移除 `class LifecycleManagerClient` 中的 `node_`：[PR2469](https://github.com/ros-navigation/navigation2/pull/2469)
- 移除 `class ControllerServer` 中的 `rclcpp_node_`：[PR2459](https://github.com/ros-navigation/navigation2/pull/2459)、[PR2479](https://github.com/ros-navigation/navigation2/pull/2479)
- 移除 `class PlannerServer` 中的 `rclcpp_node_`：[PR2459](https://github.com/ros-navigation/navigation2/pull/2459)、[PR2480](https://github.com/ros-navigation/navigation2/pull/2480)
- 移除 `class AmclNode` 中的 `rclcpp_node_`：[PR2483](https://github.com/ros-navigation/navigation2/pull/2483)
- 移除 `class Costmap2DROS` 中的 `rclcpp_node_` 与 `clinet_node_`：[PR2489](https://github.com/ros-navigation/navigation2/pull/2489)
- 移除 `class LifecycleNode` 中的 `rclcpp_node_`：[PR2993](https://github.com/ros-navigation/navigation2/pull/2993)

这些 PR 中部分 API 有变更：

- [PR2489](https://github.com/ros-navigation/navigation2/pull/2489) 移除 `class nav2_costmap_2d::Layer` 初始化函数中的参数 `client_node`、`rclcpp_node`，并添加参数 `callback_group`。`callback_group` 用于替代 `rclcpp_node`。
- [PR2993](https://github.com/ros-navigation/navigation2/pull/2993) 移除 `class nav2_util::LifecycleNode` 构造函数中的参数 `use_rclcpp_node`。

## API Change for nav2_core（nav2_core API 变更）

[PR 2976](https://github.com/ros-navigation/navigation2/pull/2976) 修改 `nav2_core::Controller` 与 `nav2_core::Smoother` 的 API：将 shared pointer 引用 `(const shared_ptr<> &)` 替换为 shared pointer `(shared_ptr<>)`。
使用 shared pointer 引用意味着 shared pointer 计数器从未递增。

## Extending the BtServiceNode to process Service-Results（扩展 BtServiceNode 以处理 Service 结果）

[此 PR 2481](https://github.com/ros-navigation/navigation2/pull/2481) 与 [PR 2992](https://github.com/ros-navigation/navigation2/pull/2992) 处理 [此 ticket](https://github.com/ros-navigation/navigation2/issues/2467) 与 [此 ticket](https://github.com/ros-navigation/navigation2/issues/2968)，并向 `BtServiceNode` 类添加 virtual `on_completion()` 函数（[见此处](https://github.com/ros-navigation/navigation2/blob/c417e2fd267e1dfa880b7ff9d37aaaa7b5eab9ca/nav2_behavior_tree/include/nav2_behavior_tree/bt_service_node.hpp)）。
类似已有的 virtual `on_wait_for_result()`，可在子类中重写以响应相应事件并执行用户定义操作。
`on_completion()` 在 `BtServiceNode` 的 service 交互成功完成后调用。

```
/**
* @brief Function to perform some user-defined operation upon successful
* completion of the service. Could put a value on the blackboard.
* @param response can be used to get the result of the service call in the BT Node.
* @return BT::NodeStatus Returns SUCCESS by default, user may override to return another value
*/
virtual BT::NodeStatus on_completion(std::shared_ptr<typename ServiceT::Response>/*response*/)
{
  return BT::NodeStatus::SUCCESS;
}

```

返回的 `BT::NodeStatus` 将设置 BT 节点的当前状态。由于该函数可访问 service 结果，返回的 node status 可依赖这些 service 结果。
引入 `on_completion()` 不影响 `BtServiceNode` 的正常行为，因为默认实现仍在 service 交互成功完成时返回 `BT::NodeStatus::SUCCESS`。

## Including new Rotation Shim Controller Plugin（新增 Rotation Shim Controller 插件）

[此 PR 2718](https://github.com/ros-navigation/navigation2/pull/2718) 引入新 `nav2_rotation_shim_controller`。该 controller 检查机器人与 newly received path 的大致航向差。若在阈值内，将请求交给 primary controller 执行。若超出阈值，该 controller 将机器人旋转至该路径航向。进入容差后，control execution 从 rotation shim controller 交给 primary controller 插件。此时机器人仍在旋转，允许 current plugin 接管以实现平滑 hand off 进入路径跟踪。

Rotation Shim Controller 适用于：

- 可原地旋转的机器人，如差分与全向机器人。
- 偏好原地旋转而非在新路径航向与当前航向差异较大时 “spiral out”。
- 使用非运动学可行 planner，如 NavFn、Theta* 或 Smac 2D（可行 planner 如 Smac Hybrid-A* 与 State Lattice 从机器人实际起始航向开始搜索，无需旋转）。

## Spawning the robot in Gazebo（在 Gazebo 中生成机器人）

[此 PR 2473](https://github.com/ros-navigation/navigation2/pull/2473) 删除 nav2_bringup 目录内的 `nav2_gazebo_spawner` 软件包。建议在 gazebo 中使用 `gazebo_ros` 的 [spawn_entity.py](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/ros2/gazebo_ros/scripts/spawn_entity.py) Node 生成机器人，而不是 `nav2_gazebo_spawner`。
请注意：

- gazebo 应同时加载 `libgazebo_ros_init.so` 与 `libgazebo_ros_factory.so` 才能正常工作。
- spawn_entity 节点尚不能在 launch 文件中将 /tf 与 /tf_static remap 到 tf 与 tf_static，仅用于多机器人场景。通过在 SDF 文件中每个发布 transform 的插件下的 ros2 tag 添加 remap 参数 `<remapping>/tf:=tf</remapping>` `<remapping>/tf_static:=tf_static</remapping>` 解决。区分不同机器人的 tf 至关重要。

## Recovery Behavior Timeout（Recovery 行为超时）

Nav2 中的 recoveries（spin 与 backup）现在其 BT 节点中有 `time_allowance` 端口，在其 actions 中有 request 字段以指定超时。这有助于确保机器人在卡住或无法在合理时间内完成全部后退距离时，能退出 backup 或 spin 原语行为。

## New parameter `use_final_approach_orientation` for the 3 2D planners（3 个 2D planner 的新参数 `use_final_approach_orientation`）

[Pull request 2488](https://github.com/ros-navigation/navigation2/pull/2488) 为 3 个 2D planner（Theta*、SmacPlanner2D 与 NavFn）新增参数 `use_final_approach_orientation`，默认 `false`。若 `true`，planner 生成路径的最后一个位姿的朝向将设为 approach orientation，即连接路径最后两点的向量朝向。这样可将机器人送到位置 (x,y) 而非位姿 (x,y,theta)， effectively 忽略目标朝向。
例如，对同一目标（朝向指向屏幕左侧），`use_final_approach_orientation=false`（左）与 `use_final_approach_orientation=true`（右）：

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/galactic/assets/use_final_approach_orientation_false.gif" alt="use_final_approach_orientation_false.gif" width="800">

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/galactic/assets/use_final_approach_orientation_true.gif" alt="use_final_approach_orientation_true.gif" width="800">

## SmacPlanner2D and Theta*: fix goal orientation being ignored（SmacPlanner2D 与 Theta*：修复忽略目标朝向）

[此 pull request 2488](https://github.com/ros-navigation/navigation2/pull/2488) 修复[此 issue](https://github.com/ros-navigation/navigation2/issues/2482)：目标位姿朝向被忽略（路径末端位姿朝向总是设为 0）。

## SmacPlanner2D, NavFn and Theta*: fix small path corner cases（SmacPlanner2D、NavFn 与 Theta*：修复短路径 corner case）

[此 PR 2488](https://github.com/ros-navigation/navigation2/pull/2488) 确保起点与目标距离很小时（例如在同一 costmap cell）planner 不会失败，此时输出路径由单个位姿构成。

## Change and fix behavior of dynamic parameter change detection（变更并修复动态参数变更检测行为）

[此 PR](https://github.com/ros-navigation/navigation2/pull/2576) 与 [此 PR](https://github.com/ros-navigation/navigation2/pull/2585) 修改捕获动态参数变更的方法。动机是修复 `void on_parameter_event_callback(const rcl_interfaces::msg::ParameterEvent::SharedPtr event)` 在每个节点的每个参数变更时都会被调用，导致两个不同节点有相同参数名时出现不期望的参数变更。

## Dynamic Parameters（动态参数）

新增动态参数：

- [此 PR 2592](https://github.com/ros-navigation/navigation2/pull/2592) 使大部分 Costmap2DROS 参数可动态调整
- [此 PR 2607](https://github.com/ros-navigation/navigation2/pull/2607) 使大部分 Regulated Pure Pursuit 参数可动态调整
- [此 PR 2665](https://github.com/ros-navigation/navigation2/pull/2665) 使大部分 Theta* Planner 参数可动态调整
- [此 PR 2704](https://github.com/ros-navigation/navigation2/pull/2704) 使 Waypoint Follower、Planner Server 与 Controller Server 的参数可重配置

## BT Action Nodes Exception Changes（BT Action 节点异常变更）

当 BT action 节点因网络或 action server 失败而抛出异常时，现返回 `FAILURE` 状态码，使 behavior tree 中该 action 失败并作出反应。这与之前不同：此前网络异常会传到 root tree，被视为 task 级失败，tree 无法反应。

## BT Navigator Groot Multiple Navigators（BT Navigator Groot 多 Navigator）

[此 PR 2627](https://github.com/ros-navigation/navigation2/pull/2627) 为 NavToPose 与 NavThroughPoses navigator 类型创建独立的 groot 监控参数，以便通过 ZMQ publisher 分别跟踪各 behavior tree 状态。这解决了 BT Navigator 增加多种 navigator 类型后长期存在的问题：只能实时查看 nav to poses BT 执行。BT.CPP 与 Groot 一次只支持一个静态 ZMQ 流，因此切换 tree 后必须本地 reset Groot 才能查看 Nav Through Poses BT 的实时流（若在使用）。这是 BT.CPP 与 Groot 库的状态，Nav2 内无法解决。

未来可能完全弃用使用 Groot 的 live BT 监控， partly 因该 quirk 以及几乎肯定会涌入的相关 ticket。Groot 仍将支持可视化 behavior tree XML 文件与修改，只是不再在机器人导航期间 live 可视化 BT 执行。

## Removed Kinematic Limiting in RPP（移除 RPP 中的运动学限制）

参数 `max_linear_accel` 与 `max_linear_decel` 已移除，同时移除 controller 中导致不稳定的运动学限制。若需要类似行为，请使用 ROS 生态中的 velocity smoother。

## Added Smoother Task Server（新增 Smoother Task Server）

新增 task server，加载 smoother 插件并执行以改进已有规划路径质量。可通过 SmoothPath action 节点从 behavior tree 调用 smoothing action。[PR 2569](https://github.com/ros-navigation/navigation2/pull/2569) 实现，[PR 2875](https://github.com/ros-navigation/navigation2/pull/2875) 加入首个使用 simple smoother 的插件。其他 smoother 在开发中，未来会加入。

## Removed Use Approach Velocity Scaling Param in RPP（移除 RPP 中的 Approach Velocity Scaling 参数）

参数 `use_approach_linear_velocity_scaling` 已移除，改为始终开启以帮助平滑过渡到目标。[此 PR 2701](https://github.com/ros-navigation/navigation2/pull/2701) 实现。

## Refactored AMCL motion models as plugins（AMCL 运动模型重构为插件）

[此 PR 2642](https://github.com/ros-navigation/navigation2/pull/2642) 为 AMCL 中当前使用的不同运动模型创建插件。用户可通过创建自定义 motion model 插件并在 nav2_params.yaml 中将 robot_model_type 参数改为插件名称来使用任意自定义运动模型。这样无需修改 AMCL 源码即可使用自定义运动模型。

## Dropping Support for Live Groot Monitoring of Nav2（弃用 Nav2 Live Groot 监控）

- [https://github.com/ros-navigation/navigation2/pull/2696](https://github.com/ros-navigation/navigation2/pull/2696)

这是个很好的功能想法，但从未真正成熟，尤其在 BT Navigator server 引入多种 navigator 类型之后。主要问题是 Zero-MQ 阻止用户在同一进程中产生多种 logger 类型。由于 BT nav 有多个 server，切换查看时的 hand off 从未干净，导致用户提 ticket、出现难看日志或后台 ZMQ 崩溃。BT.CPP client 不允许干净 shutdown，只能希望 ZMQ 正确处理，而它很少做到。此外 Groot 一次只支持可视化一种 tree，对经常切换 navigator 类型的应用无法用单个 groot client，造成很大挫败。

因此建议移除 Nav2 的 BT live 监控。仍可用 Groot 修改、可视化并 generally 处理 behavior tree，唯一移除的是 Nav2 执行时 live 查看正在执行的 behavior tree（过去会高亮当前节点 boxes）。该功能价值也存疑，因为 tree tick 太快，难以在系统快速移动时可视化并获得有意义的 insight。

## Replanning Only if Path is Invalid（仅当路径无效时 Replanning）

[此 PR 2591](https://github.com/ros-navigation/navigation2/pull/2591) 创建两个新 condition BT 节点，仅在路径无效时 replanning，而不是持续 replanning。这些新节点已集成到默认 BT。

## Fix CostmapLayer clearArea invert param logic（修复 CostmapLayer clearArea invert 参数逻辑）

[此 PR 2772](https://github.com/ros-navigation/navigation2/pull/2772) 修复 CostmapLayer clearArea 函数的 invert 参数逻辑，从而修正 clearAroundRobot 与 clearExceptRegion services 及其对应 BT actions 的行为。

## Dynamic Composition（动态组合）

[此 PR 2750](https://github.com/ros-navigation/navigation2/pull/2750) 为用户提供基于 ROS2 dynamic composition 的可选 bringup。可将所有 Nav2 节点组合在单进程中，而不是分别 launch，对需在严苛资源约束下优化的嵌入式用户有用。默认使用，可通过 launch 参数 `use_composition:=False` 禁用。

以下实验用 `psutil` 捕获 dynamic composition 的性能改进及 CPU、内存占用：

| CPU: Intel(R) i7-8700 (6Cores 12Threads), Memory: 32GB | cpu(%) | memory(%) |
| --- | --- | --- |
| normal multiple processes | 44 | 0.76 |
| dynamic composition (use `component_container_isolated`) | 38 | 0.23 |

dynamic composition 方式内存更低（约省 70%），CPU 更低（约省 13%）。

## BT Cancel Node（BT Cancel 节点）

[此 PR 2787](https://github.com/ros-navigation/navigation2/pull/2787) 提供抽象节点，供用户为 Nav2 栈中不同 server（如 controller_server、recovery_server 等）开发 cancel 行为。作为起点，该 PR 还提供 `CancelControl` behavior 以 cancel 给 controller_server 的 goal。作为 `CancelControl` 的补充，[此 PR 2856](https://github.com/ros-navigation/navigation2/pull/2856) 提供 cancel recoveries（如 `backup`、`spin`、`wait`）的选项。

## BT PathLongerOnApproach Node（BT PathLongerOnApproach 节点）

在 [此 PR](https://github.com/ros-navigation/navigation2/pull/2802) 中，新增 Decorator BT 节点 `PathLongerOnApproach`，用于检查并可能处理因目标附近障碍导致的路径变长。为演示该功能，新 BT `navigate_to_pose_w_replanning_goal_patience_and_recovery.xml` 既是示例，也是希望优化 process cycle time 的特定应用的即用 BT。developed BT 的 demo 如下：机器人在接近目标时暂停，看动态障碍是否移开；否则执行 replan：

障碍始终未清除，`obstacle_clearance_time` 为 3 秒：

<img src="https://docs.nav2.org/rolling/getting_started/nav2_behavior_trees/trees/nav_to_pose_and_pause_near_goal_obstacle/assets/nav2_patience_near_goal_and_clear_obstacle.gif" alt="nav2_patience_near_goal_and_clear_obstacle.gif" width="800">

障碍清除，可见机器人通过（ ideally 相同）路径：

<img src="https://docs.nav2.org/rolling/getting_started/nav2_behavior_trees/trees/nav_to_pose_and_pause_near_goal_obstacle/assets/nav2_patience_near_goal_and_go_around.gif" alt="nav2_patience_near_goal_and_go_around.gif" width="800">

## BT TruncatePathLocal Node（BT TruncatePathLocal 节点）

在 [PR 2753](https://github.com/ros-navigation/navigation2/pull/2753) 中，新增 Action BT 节点 `TruncatePathLocal`，提取机器人附近有界长度路径段，可用于碰撞检测或计算昂贵的 smoother 等。

## Constrained Smoother（Constrained Smoother）

在 [PR 2753](https://github.com/ros-navigation/navigation2/pull/2753) 中，新增 Smoother `nav2_constrained_smoother::ConstrainedSmoother`，优化平滑度、与障碍距离、保持最小转弯半径等多种路径准则。

## Replanning at a Constant Rate and if the Path is Invalid（恒定速率 Replanning 与路径无效时 Replanning）

[此 PR 2804](https://github.com/ros-navigation/navigation2/pull/2841) 引入新 behavior tree：navigate to pose 并持续 replanning，且路径无效时 replanning。
为支持新 behavior tree，引入 condition 节点 PathExpiringTimer 以恒定速率触发 replanning。

## Euclidean Distance 2D（二维欧氏距离）

[此 PR 2865](https://github.com/ros-navigation/navigation2/pull/2865) 将 nav2 中欧氏距离计算改为投影到 XY 平面（即丢弃 Z 分量信息）。
若使用 Nav2 生态外的自定义插件，可能 subtly 改变某些 BT 节点、BT Navigator、controller server、planner server 与 RPP 的行为。

## Recovery To Behavior（Recovery 更名为 Behavior）

[此 PR 2867](https://github.com/ros-navigation/docs.nav2.org/pull/298) 将 nav2_recoveries 重命名为 nav2_behaviors。

在 navigation_launch.py 中 recoveries_server → behavior_server，nav2_recoveries → nav2_behaviors。
在 nav2_params.yaml 中 recovery_plugins → behavior_plugins，nav2_recoveries → nav2_behaviors。

## Respawn Support in Launch and Lifecycle Manager（Launch 与 Lifecycle Manager 中的 Respawn 支持）

[PR 2752](https://github.com/ros-navigation/navigation2/pull/2910) 在 Nav2 中启用 respawn 支持。在 launch 文件中可将 `use_respawn` 设为 `true` 以启用崩溃 server 的 respawn。这仅在 non-composed 系统中可用，因为 composed 系统中所有 node 在同一进程，任意处崩溃都会拖垮一切（包括 lifecycle manager 本身）。即使 container 设为 respawn，也只会 respawn 空 container，不会 reload 所有 component。

该 PR 还使 lifecycle manager 能检查系统是否因崩溃而 down。若是，manager 可在给定超时内检查 server 是否重新 online。若 online，会自动 retransition 系统回 active 以自动继续任务。

## New Nav2 Velocity Smoother（新 Nav2 Velocity Smoother）

[PR 2964](https://github.com/ros-navigation/navigation2/pull/2964) 引入 `nav2_velocity_smoother`，按速度、加速度与 deadband 约束平滑 Nav2 到机器人 controller 的速度命令。详见 [Velocity Smoother（速度平滑器）](../configuration-guide/packages/13_configuring-velocity-smoother.md)。未包含在 `nav2_bringup` 的默认 bringup 中。

## Goal Checker API Changed（Goal Checker API 变更）

[PR 2965](https://github.com/ros-navigation/navigation2/pull/2965) 在 nav2_core::GoalChecker 类的 initialize 函数中增加额外参数。
额外参数为 costmap_ros 指针。用于检查目标是否碰撞，从而避免移向目标，并可通过某些 BT 插件触发 replanning。

## Added Assisted Teleop（新增 Assisted Teleop）

[PR 2904](https://github.com/ros-navigation/navigation2/pull/2904) 新增 assisted teleop behavior，以及两个新 BT 节点 AssistedTeleop 与 CancelAssistedTeleop。

---

[← Foxy → Galactic](03_foxy.md) | [迁移指南目录](index.md) | [Humble → Iron →](05_humble.md)
