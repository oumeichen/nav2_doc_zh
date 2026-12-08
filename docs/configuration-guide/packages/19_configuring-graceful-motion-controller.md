# 配置 Graceful Controller（Configuring Graceful Controller）

> 原文：[Graceful Controller](https://docs.nav2.org/configuration/packages/configuring-graceful-motion-controller.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_graceful_controller)。

graceful controller 基于 Jong Jin Park 与 Benjamin Kuipers 在 ICRA 2011 发表的 “A Smooth Control Law for Graceful Motion of Differential Wheeled Mobile Robots in 2D Environment” 实现。在本实现中，会在距机器人一定距离处设置 `motion_target`，该距离指数稳定，从而生成供机器人跟踪的平滑轨迹。

更多信息见该包的 `README`。

## Graceful Controller 参数（Graceful Controller Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `max_lookahead` | double | 1.0 | 为底层控制律选择目标位姿时使用的最大前瞻距离（m）。更远的位姿通常带来更平滑的运动，但在狭窄或杂乱环境中模拟过远位姿可能降低性能。若 controller 无法在不碰撞的情况下前向模拟到该距离，将迭代选择更靠近机器人的目标位姿。 |
| `min_lookahead` | double | 0.25 | 为底层控制律选择目标位姿时使用的最小前瞻距离（m）。当路径上出现意外障碍物时，该参数通过返回失败来避免不稳定，通常会触发重规划。 |
| `k_phi` | double | 2.0 | phi 变化率与 r 变化率之比。控制慢子系统的收敛。若为零，controller 将表现为纯 waypoint 跟踪器。较大值表示极端的位姿跟踪场景，theta 比 r 更快减小。参考论文中称为 k1。 |
| `k_delta` | double | 1.0 | 应用于航向误差反馈的常数因子。控制快子系统的收敛。值越大，机器人越快收敛到参考航向。参考论文中称为 k2。 |
| `beta` | double | 0.4 | 应用于路径曲率的常数因子。必须为正值。决定曲率增大时速度下降的快慢。 |
| `lambda` | double | 2.0 | 应用于路径曲率的常数因子。必须大于等于 1。决定曲线尖锐程度：lambda 越大曲线越陡。 |
| `v_linear_min` | double | 0.1 | 最小线速度（m/s）。 |
| `v_linear_max` | double | 0.5 | 最大线速度（m/s）。 |
| `v_angular_max` | double | 1.0 | 控制律产生的最大角速度（rad/s）。 |
| `v_angular_min_in_place` | double | 0.25 | 原地旋转时控制律产生的最小角速度（rad/s）。该值应基于机器人可控制的最小旋转速度。 |
| `slowdown_radius` | double | 1.5 | 目标位姿周围开始减速的半径（m）。 |
| `deceleration_max` | double | 2.5 | 根据到目标距离计算速度限制时使用的最大减速度（m/s²）。 |
| `initial_rotation` | bool | true | 在开始路径跟踪前，先原地旋转至目标方向。控制律可能生成朝向目标位姿的大弧线，取决于初始机器人朝向以及 `k_phi`、`k_delta`。 |
| `initial_rotation_tolerance` | double | 0.75 | 若启用 `initial_rotation`，路径朝向与机器人起始朝向之差超过该值时将触发原地旋转。若启用连续重规划，该值通常可接受；若不使用连续重规划，较低值可能表现更好。 |
| `prefer_final_rotation` | bool | true | 控制律在目标朝向与路径未对齐时可能生成大弧线。若启用，将忽略最终位姿朝向，机器人沿路径朝向跟踪，并在最后原地旋转至目标朝向。 |
| `rotation_scaling_factor` | double | 0.5 | 应用于原地旋转速度的缩放因子。 |
| `allow_backward` | bool | false | 是否允许机器人后退。 |
| `in_place_collision_tolerance` | double | 0.1 | 在达到 XY 目标容差后执行原地旋转时，用于碰撞检测的相邻位姿之间角度（rad）。 |
| `use_collision_detection` | bool | true | 是否使用碰撞检测以避开障碍物。 |
| `footprint_scaling_linear_vel` | double | 0.5 | 低于该线速度阈值（m/s）时不应用 footprint 缩放。当模拟速度超过该值时，footprint 将按当前速度与 `v_linear_max` 之比成比例扩大。若当前速度下的轨迹碰撞，controller 将以 `footprint_scaling_step` 为步长逐步降低速度重试。 |
| `footprint_scaling_factor` | double | 0.25 | 在 `v_linear_max` 时应用于机器人 footprint 的最大额外缩放因子。`0.25` 表示 footprint 在最大速度下最多可扩大至原始尺寸的 125%。实际缩放在线速度超过 `footprint_scaling_linear_vel` 后随速度线性增加。 |
| `footprint_scaling_step` | double | 0.1 | 当前速度下轨迹碰撞时，用于降低模拟速度的步长（m/s）。controller 从 `v_linear_max` 以该步长迭代降至 `footprint_scaling_linear_vel`，尝试以更低速度和更小 footprint 找到无碰撞轨迹。 |
| `obstacle_cost_margin` | int | 1 | 低于最大有效代价、被视为“接近障碍物”的代价余量。当最终接近轨迹上的最大代价在该余量范围内时，controller 使用螺旋曲线搜索更安全的替代接近角。较高值会更积极地触发搜索。必须小于最大非障碍物代价值。 |
| `final_rotation_search_step` | double | 0.1 | 搜索避开障碍物的替代最终接近角时使用的角度步长（rad）。controller 以该步长扫描各朝向，寻找使轨迹与障碍物保持更远距离的螺旋曲线接近方式。较小值搜索更精细，但计算量增加。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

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
      plugin: nav2_graceful_controller::GracefulController
      min_lookahead: 0.25
      max_lookahead: 1.0
      initial_rotation: true
      initial_rotation_threshold: 0.75
      prefer_final_rotation: true
      allow_backward: false
      k_phi: 2.0
      k_delta: 1.0
      beta: 0.4
      lambda: 2.0
      v_linear_min: 0.1
      v_linear_max: 0.5
      v_angular_max: 5.0
      v_angular_min_in_place: 0.25
      slowdown_radius: 1.5
      deceleration_max: 2.5
      footprint_scaling_linear_vel: 0.5
      footprint_scaling_factor: 0.25
      footprint_scaling_step: 0.1
      obstacle_cost_margin: 1
      final_rotation_search_step: 0.1

```
