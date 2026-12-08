# Navigation Plugins（导航插件）

> 原文：[plugins/index.html](https://docs.nav2.org/plugins/index.html)

Nav2 提供多种插件接口，便于用户创建自定义应用或算法，主要包括代价地图层（costmap layer）、规划器（planner）、控制器（controller）、行为树（behavior tree）以及行为（behavior）等插件。下文列出 ROS 2 Navigation 中已知的插件清单。若你知道或新写了插件，欢迎提交 PR 补充信息。

本页对应源文件位于 `sphinx_docs/plugins/index.rst`。编写自定义插件可参阅：

- [编写新的 Costmap2D 插件](../plugin-tutorials/docs/04_writing_new_costmap2d_plugin.md)
- [编写新的行为树插件](../plugin-tutorials/docs/02_writing_new_bt_plugin.md)
- [编写新的控制器插件](../plugin-tutorials/docs/03_writing_new_nav2controller_plugin.md)
- [编写新的规划器插件](../plugin-tutorials/docs/06_writing_new_nav2planner_plugin.md)
- [编写新的行为插件](../plugin-tutorials/docs/01_writing_new_behavior_plugin.md)
- [编写新的 Navigator 插件](../plugin-tutorials/docs/05_writing_new_navigator_plugin.md)

## Behavior-Tree Navigators（行为树导航器）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| [NavigateToPoseNavigator](https://github.com/ros-navigation/navigation2/tree/main/nav2_bt_navigator/src/navigators) | Steve Macenski | 通过行为树 action server 实现点到点导航 |
| [NavigateThroughPosesNavigator](https://github.com/ros-navigation/navigation2/tree/main/nav2_bt_navigator/src/navigators) | Steve Macenski | 通过行为树 action server 实现途经多点导航 |
| [CoverageNavigator](https://github.com/open-navigation/opennav_coverage/tree/main/opennav_coverage_navigator) | Steve Macenski | 通过行为树实现全覆盖导航（笛卡尔或 GPS） |

## Costmap Layers（代价地图层）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| [Voxel Layer](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/voxel_layer.cpp) | Eitan Marder-Eppstein | 基于深度与激光读数维护持久 3D 体素层，并用射线投射清理自由空间 |
| [Range Layer](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/range_sensor_layer.cpp) | David Lu | 用概率模型将发布 range 消息的传感器数据写入代价地图 |
| [Static Layer](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/static_layer.cpp) | Eitan Marder-Eppstein | 获取静态地图并将占据信息加载到代价地图 |
| [Inflation Layer](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/inflation_layer.cpp) | Tony Najjar | 对致命障碍做指数衰减膨胀（可选 OpenMP 并行） |
| [Legacy Inflation Layer](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/legacy_inflation_layer.cpp) | Eitan Marder-Eppstein | 对致命障碍做指数衰减膨胀（旧实现） |
| [Asymmetric Inflation Layer](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/asymmetric_inflation_layer.cpp) | Marc Blöchlinger | 依据全局路径相对路径左右侧对致命障碍做非对称膨胀 |
| [Obstacle Layer](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/obstacle_layer.cpp) | Eitan Marder-Eppstein | 由 2D 激光扫描维护持久 2D 代价地图，并用射线投射清理自由空间 |
| [Spatio-Temporal Voxel Layer](https://github.com/SteveMacenski/spatio_temporal_voxel_layer/) | Steve Macenski | 维护带时间衰减的 3D 稀疏体素栅格，通过传感器模型衰减 |
| [Non-Persistent Voxel Layer](https://github.com/SteveMacenski/nonpersistent_voxel_layer) | Steve Macenski | 维护仅由最近一组测量构成的 3D 占据栅格 |
| [Denoise Layer](https://github.com/ryzhikovas/navigation2/tree/feature-costmap2d-denoise/nav2_costmap_2d/plugins/denoise_layer.cpp) | Andrey Ryzhikov | 过滤噪声引起的孤立障碍或小障碍簇 |
| [Plugin Container Layer](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/plugin_container_layer.cpp) | Alexander Yuen | 将本层下配置的不同代价地图层组合起来，以便用不同隔离组合填充同一代价地图 |
| [Ground Consistency Layer](https://github.com/dfki-ric/nav2_ground_consistency_costmap_plugin) | Muhammad Haider Khan Lodhi | 基于 3D 地面分割的高度感知代价地图层；可与 Inflation Layer 搭配做地形感知导航 |
| [Semantic Segmentation Layer](https://github.com/kiwicampus/semantic_segmentation_layer) | Pedro Gonzalez | 基于视觉语义分割的代价地图层，使用逐像素类别掩码与配准点云做地形感知导航 |

## Costmap Filters（代价地图过滤器）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| [Keepout Filter](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/costmap_filters/keepout_filter.cpp) | Alexey Merzlyakov | 维护禁入/安全区域与优选车道 |
| [Speed Filter](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/costmap_filters/speed_filter.cpp) | Alexey Merzlyakov | 在限速区域内限制机器人最大速度 |
| [Binary Filter](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d/plugins/costmap_filters/binary_filter.cpp) | Alexey Merzlyakov | 提供二值（布尔）掩码行为以触发动作 |

## Controllers（控制器）

| Plugin Name | Creator | Description | Drivetrain support |
| --- | --- | --- | --- |
| [DWB Controller](https://github.com/ros-navigation/navigation2/tree/main/nav2_dwb_controller) | David Lu!! | 高度可配置的 DWA 实现，带插件接口 | Differential, Omnidirectional, Legged |
| [TEB Controller](https://github.com/rst-tu-dortmund/teb_local_planner) | Christoph Rösmann | 类 MPC 控制器，适用于阿克曼、差速与全向机器人 | Ackermann, Legged, Omnidirectional, Differential |
| [Regulated Pure Pursuit](https://github.com/ros-navigation/navigation2/tree/main/nav2_regulated_pure_pursuit_controller) | Steve Macenski | 面向服务/工业机器人的 Pure Pursuit 变体，带自适应特性 | Ackermann, Legged, Differential |
| [MPPI Controller](https://github.com/ros-navigation/navigation2/tree/main/nav2_mppi_controller) | Steve Macenski Aleksei Budyakov | 预测型 MPC 控制器，代价函数模块化可定制，可完成多种任务 | Differential, Omni, Ackermann |
| [Rotation Shim Controller](https://github.com/ros-navigation/navigation2/tree/main/nav2_rotation_shim_controller) | Steve Macenski | “垫片”控制器：先旋转至路径朝向，再交给主控制器跟踪 | Differential, Omni, model rotate in place |
| [Graceful Controller](https://github.com/ros-navigation/navigation2/tree/main/nav2_graceful_controller) | Alberto Tudela | 基于位姿跟踪控制律生成平滑轨迹的控制器 | Differential, Omni, Legged |
| [Vector Pursuit Controller](https://github.com/blackcoffeerobotics/vector_pursuit_controller) | Black Coffee Robotics | 基于向量追赶算法，适合高速精确路径跟踪 | Differential, Ackermann, Legged |

## Planners（规划器）

| Plugin Name | Creator | Description | Drivetrain support |
| --- | --- | --- | --- |
| [NavFn Planner](https://github.com/ros-navigation/navigation2/tree/main/nav2_navfn_planner) | Eitan Marder-Eppstein & Kurt Konolige | 使用 A* 或 Dijkstra 扩展的导航函数，将机器人视为 2D 全向质点 | Differential, Omnidirectional, Legged |
| [SmacPlannerHybrid(formerly SmacPlanner)](https://github.com/ros-navigation/navigation2/tree/main/nav2_smac_planner) | Steve Macenski | SE2 Hybrid-A*，支持 Dubin 或 Reeds-Shepp 运动模型，含平滑与多分辨率查询；适合汽车/类车/阿克曼，运动学可行 | Ackermann, Differential, Omnidirectional, Legged |
| [SmacPlanner2D](https://github.com/ros-navigation/navigation2/tree/main/nav2_smac_planner) | Steve Macenski | 2D A*，支持 4 或 8 连通邻域，含平滑与多分辨率查询 | Differential, Omnidirectional, Legged |
| [SmacPlannerLattice](https://github.com/ros-navigation/navigation2/tree/main/nav2_smac_planner) | Steve Macenski | 状态格规划器，使用预生成最小控制集做运动学可行规划；含 Ackermann/差速/全向/腿式等生成脚本 | Differential, Omnidirectional, Ackermann, Legged, Arbitrary / Custom |
| [ThetaStarPlanner](https://github.com/ros-navigation/navigation2/tree/main/nav2_theta_star_planner) | Anshumaan Singh | Theta* 实现，支持 4 或 8 连通邻域，将机器人视为 2D 全向质点 | Differential, Omnidirectional |

## Smoothers（平滑器）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| [Simple Smoother](https://github.com/ros-navigation/navigation2/tree/main/nav2_smoother) | Steve Macenski | 面向不可行路径（如 2D 规划器结果）的简单路径平滑器 |
| [Constrained Smoother](https://github.com/ros-navigation/navigation2/tree/main/nav2_constrained_smoother) | Matej Vargovcik & Steve Macenski | 用约束求解优化平滑度、离障距离等，并保持最小转弯半径 |
| [Savitzky-Golay Smoother](https://github.com/ros-navigation/navigation2/tree/main/nav2_smoother) | Steve Macenski | 用 Savitzky-Golay 滤波做数字信号处理式路径去噪平滑 |

## Behaviors（行为）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| [Clear Costmap](https://github.com/ros-navigation/navigation2/blob/main/nav2_costmap_2d/src/clear_costmap_service.cpp) | Eitan Marder-Eppstein | 在感知错误或机器人卡住时清空指定代价地图的服务 |
| [Spin](https://github.com/ros-navigation/navigation2/tree/main/nav2_behaviors/plugins) | Steve Macenski | 可配置角度的原地旋转，用于清理自由空间并帮助摆脱局部失败 |
| [Back Up](https://github.com/ros-navigation/navigation2/tree/main/nav2_behaviors/plugins) | Brian Wilcox | 可配置距离的后退，用于从卡住场景中脱出 |
| [Wait](https://github.com/ros-navigation/navigation2/tree/main/nav2_behaviors/plugins) | Steve Macenski | 可配置等待时间，应对人流等时变障碍或等待更多传感器数据 |
| [Drive On Heading](https://github.com/ros-navigation/navigation2/tree/main/nav2_behaviors/plugins) | Joshua Wallace | 沿当前朝向行驶可配置距离 |
| [Assisted Teleop](https://github.com/ros-navigation/navigation2/tree/main/nav2_behaviors/plugins) | Joshua Wallace | 辅助遥操作：缩放遥操指令以防止碰撞 |

## Waypoint Task Executors（航点任务执行器）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| [WaitAtWaypoint](https://github.com/ros-navigation/navigation2/tree/main/nav2_waypoint_follower/plugins/wait_at_waypoint.cpp) | Fetullah Atas | 到达航点时执行等待行为 |
| [PhotoAtWaypoint](https://github.com/ros-navigation/navigation2/tree/main/nav2_waypoint_follower/plugins/photo_at_waypoint.cpp) | Fetullah Atas | 到达航点时拍照并保存到指定目录 |
| [InputAtWaypoint](https://github.com/ros-navigation/navigation2/tree/main/nav2_waypoint_follower/plugins/input_at_waypoint.cpp) | Steve Macenski | 到达航点后等待用户输入再继续下一航点 |

## Goal Checkers（目标检查器）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| [SimpleGoalChecker](https://github.com/ros-navigation/navigation2/blob/main/nav2_controller/plugins/simple_goal_checker.cpp) | David Lu!! | 检查机器人是否在目标的平移与旋转容差内 |
| [StoppedGoalChecker](https://github.com/ros-navigation/navigation2/blob/main/nav2_controller/plugins/stopped_goal_checker.cpp) | David Lu!! | 在平移/旋转容差基础上，还要求速度低于阈值 |
| [PositionGoalChecker](https://github.com/ros-navigation/navigation2/blob/main/nav2_controller/plugins/position_goal_checker.cpp) | Prabhav Saxena | 仅检查平移距离是否到达目标，不要求朝向收敛 |
| [AxisGoalChecker](https://github.com/ros-navigation/navigation2/blob/main/nav2_controller/plugins/axis_goal_checker.cpp) | Guillaume Doisy & Tony Najjar | 检查沿路径方向与垂直方向（横向偏差）是否在容差内 |
| [AdaptiveToleranceGoalChecker](https://github.com/ros-navigation/navigation2/blob/main/nav2_controller/plugins/adaptive_tolerance_goal_checker.cpp) | David Grbac | 使用两级平移容差，并检查旋转距离是否到达目标 |

## Progress Checkers（进度检查器）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| [SimpleProgressChecker](https://github.com/ros-navigation/navigation2/blob/main/nav2_controller/plugins/simple_progress_checker.cpp) | David Lu!! | 检查在给定时间内是否至少移动了最小距离以向目标推进 |
| [PoseProgressChecker](https://github.com/ros-navigation/navigation2/blob/main/nav2_controller/plugins/pose_progress_checker.cpp) | Guillaume Doisy | 检查在给定时间内是否至少移动了最小距离或角度以向目标推进 |

## Path Handlers（路径处理器）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| FeasiblePathHandler | Maurice Alexander Purnawan | 将全局路径变换到局部代价地图坐标系，裁剪到代价地图范围内相关段，并处理原地旋转与尖点（cusp）裁剪 |

## Behavior Tree Nodes（行为树节点）

### Action 插件

| Action Plugin Name | Creator | Description |
| --- | --- | --- |
| [Back Up Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/back_up_action.cpp) | Michael Jeronimo | 调用后退行为 action |
| [Drive On Heading Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/drive_on_heading_action.cpp) | Joshua Wallace | 调用沿朝向行驶行为 action |
| [Assisted Teleop Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/assisted_teleop_action.cpp) | Joshua Wallace | 调用辅助遥操作行为 action |
| [Clear Entire Costmap Service](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/clear_costmap_service.cpp) | Carl Delsey | 调用清空整张代价地图服务 |
| [Clear Costmap Except Region Service](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/clear_costmap_service.cpp) | Guillaume Doisy | 调用保留区域外清空代价地图服务 |
| [Clear Costmap Around Robot Service](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/clear_costmap_service.cpp) | Guillaume Doisy | 调用清空机器人周围代价地图服务 |
| [Compute Path to Pose Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/compute_path_to_pose_action.cpp) | Michael Jeronimo | 调用 Nav2 规划器服务器 |
| [Smooth Path Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/smooth_path_action.cpp) | Matej Vargovcik | 调用 Nav2 平滑器服务器 |
| [Follow Path Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/follow_path_action.cpp) | Michael Jeronimo | 调用 Nav2 控制器服务器 |
| [Navigate to Pose Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/navigate_to_pose_action.cpp) | Michael Jeronimo | 供其他 BehaviorTree.CPP 行为树将 Navigation2 作为子树 action 调用 |
| [Reinitialize Global Localization Service](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/reinitialize_global_localization_service.cpp) | Carl Delsey | 将 AMCL 重新初始化到新位姿 |
| [Spin Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/spin_action.cpp) | Carl Delsey | 调用旋转行为 action |
| [Wait Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/wait_action.cpp) | Steve Macenski | 调用等待行为 action |
| [Truncate Path](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/truncate_path_action.cpp) | Francisco Martín | 截短路经 |
| [Truncate Path Local](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/truncate_path_local_action.cpp) | Matej Vargovcik | 提取机器人附近路径段 |
| [Planner Selector](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/planner_selector_node.cpp) | Pablo Iñigo Blasco | 根据话题输入选择全局规划器，否则使用默认 planner id |
| [Controller Selector](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/controller_selector_node.cpp) | Pablo Iñigo Blasco | 根据话题输入选择控制器，否则使用默认 controller id |
| [Goal Checker Selector](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/goal_checker_selector_node.cpp) | Pablo Iñigo Blasco | 根据话题输入选择目标检查器，否则使用默认 goal checker id |
| [Smoother Selector](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/smoother_selector_node.cpp) | Owen Hooper | 根据话题输入选择平滑器，否则使用默认 smoother id |
| [Progress Checker Selector](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/progress_checker_selector_node.cpp) | Steve Macenski | 根据话题输入选择进度检查器，否则使用默认 progress checker id |
| [Path Handler Selector](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/path_handler_selector_node.cpp) | Maurice Alexander Purnawan | 根据话题输入选择路径处理器，否则使用默认 path handler id |
| [Navigate Through Poses](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/navigate_through_poses_action.cpp) | Steve Macenski | 供其他 BehaviorTree.CPP 行为树调用 Nav2 的 NavThroughPoses action |
| [Remove Passed Goals](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/remove_passed_goals_action.cpp) | Steve Macenski | 移除已通过或容差内的途经点，便于重规划时剔除旧点 |
| [Remove In Collision Goals](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/remove_in_collision_goals_action.cpp) | Tony Najjar | 移除足迹或点代价高于阈值的目标位姿 |
| [Compute Path Through Poses](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/compute_path_through_poses_action.cpp) | Steve Macenski | 使用指定规划器插件规划途经一组位姿的路径（非单一终点） |
| [Compute Route](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/compute_route_action.cpp) | Steve Macenski | 在导航图上计算 Route，返回稠密路径以及稀疏路由节点与边 |
| [Compute And Track Route](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/compute_and_track_route_action.cpp) | Steve Macenski | 同上计算 Route，并主动跟踪进度、触发路由上下文语义操作 |
| [Cancel Control Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/controller_cancel_node.cpp) | Pradheep Padmanabhan | 取消 Nav2 控制器服务器 |
| [Cancel BackUp Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/back_up_cancel_node.cpp) | Pradheep Padmanabhan | 取消后退行为 action |
| [Cancel Spin Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/spin_cancel_node.cpp) | Pradheep Padmanabhan | 取消旋转行为 action |
| [Cancel Wait Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/wait_cancel_node.cpp) | Pradheep Padmanabhan | 取消等待行为 action |
| [Cancel Route Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/compute_and_track_route_cancel_node.cpp) | Steve Macenski | 取消 ComputeAndTrackRoute action |
| [Cancel Drive on Heading Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/drive_on_heading_cancel_node.cpp) | Joshua Wallace | 取消沿朝向行驶行为 action |
| [Cancel Assisted Teleop Action](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/assisted_teleop_cancel_node.cpp) | Joshua Wallace | 取消辅助遥操作行为 action |
| [Cancel Complete Coverage Action](https://github.com/open-navigation/opennav_coverage/blob/main/opennav_coverage_bt/src/cancel_complete_coverage_path.cpp) | Steve Macenski | 取消全覆盖路径计算 |
| [Compute Complete Coverage Path Action](https://github.com/open-navigation/opennav_coverage/blob/main/opennav_coverage_bt/src/compute_complete_coverage_path.cpp) | Steve Macenski | 调用覆盖规划服务器 |
| [Get Pose From Path Action](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/action/get_pose_from_path_action.cpp) | Marc Morcos | 从路径中提取一个位姿 |
| [Dock Robot Action](https://github.com/ros-navigation/navigation2/blob/main/nav2_docking/opennav_docking_bt/src/dock_robot.cpp) | Steve Macenski | 调用对接（dock）机器人 action |
| [Undock Robot Action](https://github.com/ros-navigation/navigation2/blob/main/nav2_docking/opennav_docking_bt/src/undock_robot.cpp) | Steve Macenski | 调用脱离对接（undock）机器人 action |
| [Concatenate Paths Action](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/action/concatenate_paths_action.cpp) | Steve Macenski | 拼接两条路径 |
| [Get Current Pose Action](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/action/get_current_pose_action.cpp) | Steve Macenski | 获取当前位姿并写入黑板 |
| [Append Goal Pose To Goals Action](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/action/append_goal_pose_to_goals_action.cpp) | Steve Macenski | 将一个目标位姿追加到目标向量 |
| [Extract Route Nodes To Goals Action](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/action/extract_route_nodes_as_goals_action.cpp) | Steve Macenski | 将 Route 节点转换为 Goals |
| [Get Next Few Goals Action](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/action/get_next_few_goals_action.cpp) | Steve Macenski | 从目标向量取得接下来的 N 个目标 |
| [Toggle Collision Monitor Service](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/action/toggle_collision_monitor_service.cpp) | David Grbac | 调用切换碰撞监视器服务 |
| [Follow Object](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/action/follow_object_action.cpp) | Alberto Tudela | 动态跟随物体 |
| [Cancel Follow Object](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/action/follow_object_cancel_node.cpp) | Alberto Tudela | 取消跟随物体 action |
| [Validate Path](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/validate_path_action.cpp) | Joshua Wallace | 检查路径上是否存在 LETHAL 障碍以验证路径有效性 |
| [Check Stop Status](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/check_stop_status_action.cpp) | Tony Najjar | 检查机器人是否已停止持续一段时间 |
| [Check Pose Occupancy](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/action/check_pose_occupancy_action.cpp) | Maurice Alexander Purnawan | 检查某位姿是否被占据 |

### Condition 插件

| Condition Plugin Name | Creator | Description |
| --- | --- | --- |
| [Goal Reached Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/goal_reached_condition.cpp) | Carl Delsey | 检查是否在容差内到达目标 |
| [Goal Updated Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/goal_updated_condition.cpp) | Aitor Miguel Blanco | 检查目标是否被抢占/更新 |
| [Global Updated Goal Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/globally_updated_goal_condition.cpp) | Joshua Wallace | 在全局行为树上下文中检查目标是否被抢占 |
| [Initial Pose received Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/initial_pose_received_condition.cpp) | Carl Delsey | 检查初始位姿是否已设置 |
| [Is Stuck Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/is_stuck_condition.cpp) | Michael Jeronimo | 检查机器人是否在推进或卡住 |
| [Transform Available Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/transform_available_condition.cpp) | Steve Macenski | 检查某 TF 变换是否可用；成功后后续调用也返回成功 |
| [Distance Traveled Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/distance_traveled_condition.cpp) | Sarthak Mittal | 检查机器人是否已行驶给定距离 |
| [Time Expired Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/time_expired_condition.cpp) | Sarthak Mittal | 检查给定时间段是否已过 |
| [Is Battery Low Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/is_battery_low_condition.cpp) | Sarthak Mittal | 检查电量百分比是否低于指定值 |
| [Path Expiring Timer](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/path_expiring_timer_condition.cpp) | Joshua Wallace | 检查定时器是否到期；路径更新时重置定时器 |
| [Are Error Codes Present](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/are_error_codes_present_condition.cpp) | Joshua Wallace | 检查指定错误码是否存在 |
| [Would A Controller Recovery Help](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/would_a_controller_recovery_help_condition.cpp) | Joshua Wallace | 检查控制器恢复是否有助于清除控制器服务器错误码 |
| [Would A Planner Recovery Help](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/would_a_planner_recovery_help_condition.cpp) | Joshua Wallace | 检查规划器恢复是否有助于清除规划器服务器错误码 |
| [Would A Smoother Recovery Help](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/would_a_smoother_recovery_help_condition.cpp) | Joshua Wallace | 检查平滑器恢复是否有助于清除平滑器服务器错误码 |
| [Would A Route Recovery Help](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/would_a_route_recovery_help_condition.cpp) | Steve Macenski | 检查 Route 恢复是否有助于清除路由服务器错误码 |
| [Is Battery Charging Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/is_battery_charging_condition.cpp) | Alberto Tudela | 检查电池是否在充电 |
| [Are Poses Near Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/are_poses_near_condition.cpp) | Steve Macenski | 检查两个位姿是否彼此接近 |
| [Is Goal Nearby Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/is_goal_nearby_condition.cpp) | Jakub Chudziński | 根据剩余路径长度判断机器人是否接近目标 |
| [Is Within Path Tracking Bounds Condition](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/condition/is_within_path_tracking_bounds_condition.cpp) | Berkan Tali | 检查机器人是否在路径跟踪边界内 |

### Decorator 插件

| Decorator Plugin Name | Creator | Description |
| --- | --- | --- |
| [Rate Controller](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/decorator/rate_controller.cpp) | Michael Jeronimo | 将子节点节流到给定频率 |
| [Distance Controller](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/decorator/distance_controller.cpp) | Sarthak Mittal | 按机器人行驶距离 tick 子节点 |
| [Speed Controller](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/decorator/speed_controller.cpp) | Sarthak Mittal | 按当前速度将子节点节流到相应频率 |
| [Goal Updater](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/decorator/goal_updater_node.cpp) | Francisco Martín | 通过话题订阅更新目标 |
| [Single Trigger](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/decorator/single_trigger_node.cpp) | Steve Macenski | 每次行为树运行仅触发下方节点/子树一次 |
| [PathLongerOnApproach](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/decorator/path_longer_on_approach.cpp) | Pradheep Padmanabhan | 接近目标时，若新全局路径显著长于旧路径则触发子节点 |
| [GoalUpdatedController](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/plugins/decorator/goal_updated_controller.cpp) | Sophia Koffler | 目标更新时 tick 子节点 |

### Control 插件

| Control Plugin Name | Creator | Description |
| --- | --- | --- |
| [Pipeline Sequence](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/control/pipeline_sequence.cpp) | Carl Delsey | Sequence 变体：即使另一子节点在 running，也会重新 tick 先前子节点 |
| [Recovery](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/control/recovery_node.cpp) | Carl Delsey | 须有 2 个子节点；第一个成功则成功。第一个失败时 tick 第二个；若第二个成功则重试第一个并返回其结果 |
| [Round Robin](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/control/round_robin_node.cpp) | Mohammad Haghighipanah | 依次 tick 第 i 个子节点直至有结果，再转到 i+1 |
| [Nonblocking Sequence](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/control/nonblocking_sequence.cpp) | Alexander Yuen | Sequence 变体：即使子节点返回 running 也会走完整段序列；再次 tick 时会对已成功子节点再 tick 一次，避免锁住陈旧状态 |
| [Persistent Sequence](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/control/persistent_sequence.cpp) | Enjoy Robotics | Sequence 变体，将 `current_child_idx` 作为双向端口暴露 |
| [Pause Resume Controller](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree/plugins/control/pause_resume_controller.cpp) | Enjoy Robotics | 通过服务调用暂停/恢复行为树执行 |

## Route Plugins（路由插件）

### Edge Scorers（边打分器）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| DistanceScorer | Steve Macenski | 按边长度打分，可选按相对速度限制缩放 |
| TimeScorer | Steve Macenski | 按边遍历时间打分（绝对速度限制或历史遍历时间） |
| PenaltyScorer | Steve Macenski | 使用静态语义惩罚打分 |
| SemanticScorer | Steve Macenski | 使用边和/或节点上存储的语义数据打分 |
| StartPoseOrientationScorer | Alex Yuen | 根据初始位姿与起始边朝向打分 |
| GoalPoseOrientationScorer | Alex Yuen | 根据目标位姿与目标边朝向打分 |
| DynamicEdgesScorer | Steve Macenski | 根据动态设置的服务代价和/或封闭状态打分 |

### Route Operations（路由操作）

| Plugin Name | Creator | Description |
| --- | --- | --- |
| AdjustSpeedLimit | Steve Macenski | 使用边上的语义数据调整机器人限速 |
| CollisionMoniter | Steve Macenski | 在跟踪路由时检查近期是否会发生碰撞（原文拼写为 CollisionMoniter） |
| TimeMarker | Steve Macenski | 将边的遍历时间记录到边的元数据 |
| ReroutingService | Steve Macenski | 由外部服务器触发重路由 |
| TriggerEvent | Steve Macenski | 基于可配置的服务器名称触发事件 |

### Graph File Parsers（图文件解析器）

目前仅支持 `geojson` 解析。
