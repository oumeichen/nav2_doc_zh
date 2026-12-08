# 配置 Rotation Shim Controller（Configuring Rotation Shim Controller）

> 原文：[Rotation Shim Controller](https://docs.nav2.org/configuration/packages/configuring-rotation-shim-controller.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_rotation_shim_controller)。

`nav2_rotation_shim_controller` 会检查机器人与新接收路径的大致航向差。若在阈值内，将把请求交给 `primary_controller` 执行任务。若超出阈值，该 controller 将原地旋转机器人使其朝向路径航向。一旦进入容差范围，控制执行将从 rotation shim controller 移交给 primary controller 插件。此时，机器人的主插件将接管以实现平滑交接。

当 `rotate_to_goal_heading` 参数设为 true 时，该 controller 还可在达到 goal checker 的 XY 目标容差时重新接管机器人。此时，机器人将旋转至目标航向，直到 goal checker 确认到达目标并结束当前导航任务。

`RotationShimController` 最适用于：

- 可原地旋转的机器人，例如差速与全向机器人。
- 在开始跟踪与机器人当前航向显著不同的新路径时，偏好原地旋转——或在为任务调优 controller 时，紧转弯难以实现。
- 使用非运动学可行 planner，如 NavFn、Theta* 或 Smac 2D（可行 planner 如 Smac Hybrid-A* 与 State Lattice 会从机器人实际起始航向开始搜索，无需旋转，因为其路径保证满足物理约束）。

更多信息见该包的 `README`。

## Rotation Shim Controller 参数（Rotation Shim Controller Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `angular_dist_threshold` | double | 0.785 | 偏离路径航向、触发旋转的最大角度距离（rad）。 |
| `angular_disengage_threshold` | double | 0.3925 | Jazzy 新增：脱离路径航向前的阈值（rad）。Jazzy 之前，脱离发生在 `angular_dist_threshold` 处。这允许在接管前更好地对齐，再交给子 controller。 |
| `forward_sampling_distance` | double | 0.5 | 沿路径向前选取采样点以近似路径航向的距离（m）。该距离不应大于 path handler 的 prune distance。 |
| `rotate_to_heading_angular_vel` | double | 1.8 | 旋转至路径航向时使用的角速度（rad/s）。 |
| `primary_controller` | string | N/A | 旋转至航向后用于实际控制行为的内部 controller 插件。 |
| `max_angular_accel` | double | 3.2 | 旋转至航向时的最大角加速度（rad/s²）。 |
| `max_cost_threshold` | double | 254.0 | 检测碰撞的最大 footprint 代价阈值。默认为 254.0，即 LETHAL_OBSTACLE。必要时可调整以匹配 primary controller 插件的行为。 |
| `simulate_ahead_time` | double | 1.0 | 前向模拟旋转命令以检查碰撞的时间（s）。若检测到碰撞，将控制权交回 primary controller 插件。 |
| `rotate_to_goal_heading` | bool | false | 若为 true，当机器人处于目标的 XY 容差内时，rotationShimController 将重新接管机器人并开始旋转至目标航向。 |
| `rotate_to_heading_once` | bool | false | 若为 true，rotationShimController 仅在新目标上旋转至航向一次，而非每次设置路径时都旋转。 |
| `closed_loop` | bool | true | 若为 false，rotationShimController 将使用上次命令速度作为下一迭代的当前速度。当加速度限制设置合理且机器人 controller 响应良好时，这是合理假设。若为 true，将使用里程计估计机器人当前速度。此时源数据应具有高频率与低延迟以补偿控制延迟。 |
| `use_path_orientations` | bool | false | 若为 true，controller 将使用路径点的朝向来计算路径航向，而非由路径点相对位置计算。若为 false，controller 将由路径点相对位置计算航向，而不使用路径点朝向。适用于 Smac Planner 等可行 planner，其生成带前向与倒车朝向的可行路径。 |

## 示例（Example）

```
controller_server:
  ros__parameters:
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    progress_checker_plugins: ["progress_checker"] # progress_checker_plugin: "progress_checker" For Humble and older
    goal_checker_plugins: ["goal_checker"]
    controller_plugins: ["FollowPath"]

    progress_checker:
      plugin: "nav2_controller::SimpleProgressChecker"
      required_movement_radius: 0.5
      movement_time_allowance: 10.0
    goal_checker:
      plugin: "nav2_controller::SimpleGoalChecker"
      xy_goal_tolerance: 0.25
      yaw_goal_tolerance: 0.25
      stateful: True
    FollowPath:
      plugin: "nav2_rotation_shim_controller::RotationShimController"
      angular_dist_threshold: 0.785
      forward_sampling_distance: 0.5
      angular_disengage_threshold: 0.3925
      rotate_to_heading_angular_vel: 1.8
      max_angular_accel: 3.2
      max_cost_threshold: 254.0
      simulate_ahead_time: 1.0
      rotate_to_goal_heading: false

      # Primary controller params can be placed here below
      primary_controller:
        plugin: "nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController"
        # ...

```
