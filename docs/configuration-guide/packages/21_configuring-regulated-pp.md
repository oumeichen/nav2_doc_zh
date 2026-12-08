# 配置 Regulated Pure Pursuit（Configuring Regulated Pure Pursuit）

> 原文：[Regulated Pure Pursuit](https://docs.nav2.org/configuration/packages/configuring-regulated-pp.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_regulated_pure_pursuit_controller)。

Regulated Pure Pursuit controller 实现了 Pure Pursuit controller 的变体，专门针对服务/工业机器人需求。它根据路径曲率调节线速度，有助于减少高速通过盲弯时的 overshoot，使运行更安全。它在路径跟踪方面也优于目前任何其他 Pure Pursuit 变体。它还具有在接近其他障碍物时减速的启发式，可在潜在碰撞附近自动减速。它还实现了 Adaptive lookahead point 特性，可按速度缩放，以在更大范围的平移速度下获得更稳定的行为。它还实现了 Dynamic Window Pure Pursuit 算法，在显式考虑速度与加速度约束的同时计算最优路径跟踪速度命令。

以下视频比较 Pure Pursuit（PP）、Adaptive Pure Pursuit（APP）、Regulated Pure Pursuit（RPP）与 Dynamic Window Pure Pursuit（DWPP）。

**仿真结果**

[▶ 观看视频](https://www.youtube.com/watch?v=fIKk4Q_rvLM)

**真实机器人实验**

[▶ 观看视频](https://www.youtube.com/watch?v=H6r3x1AhsjM)

更多信息见该包的 `README`。

若你在论文中使用 Regulated Pure Pursuit Controller 算法或本仓库软件，请引用：

- Macenski, S. Singh, F. Martin, J. Gines, [Regulated Pure Pursuit for Robot Path Tracking](https://arxiv.org/abs/2305.20026). Autonomous Robots, 2023.

若你在论文中使用 Dynamic Window Pure Pursuit Controller 算法或本仓库软件，请引用：

- Ohnishi, M. Takahashi, [DWPP: Dynamic Window Pure Pursuit Considering Velocity and Acceleration Constraints](https://arxiv.org/abs/2601.15006). arXiv:2601.15006., 2026.

## Regulated Pure Pursuit 参数（Regulated Pure Pursuit Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `max_linear_vel` | double | 0.5 | 使用的最大线速度（m/s）。此前为 `desired_linear_vel`。 |
| `min_linear_vel` | double | -0.5 | `use_dynamic_window` 为 true 时使用的最小线速度（m/s）。 |
| `max_angular_vel` | double | 2.5 | `use_dynamic_window` 为 true 时使用的最大角速度（rad/s）。 |
| `min_angular_vel` | double | -2.5 | `use_dynamic_window` 为 true 时使用的最小角速度（rad/s）。 |
| `max_linear_accel` | double | 2.5 | `use_dynamic_window` 为 true 时使用的最大线加速度（m/s²）。 |
| `max_linear_decel` | double | -2.5 | `use_dynamic_window` 为 true 时使用的最大线减速度（m/s²）。 |
| `max_angular_accel` | double | 3.2 | 使用的最大角加速度（rad/s²）。 |
| `max_angular_decel` | double | -3.2 | `use_dynamic_window` 为 true 时使用的最大角减速度（rad/s²）。 |
| `lookahead_dist` | double | 0.6 | 当 `use_velocity_scaled_lookahead_dist` 为 `false` 时，用于寻找 lookahead 点的 lookahead 距离（m）。 |
| `min_lookahead_dist` | double | 0.3 | 当 `use_velocity_scaled_lookahead_dist` 为 `true` 时的最小 lookahead 距离（m）阈值。 |
| `max_lookahead_dist` | double | 0.9 | 当 `use_velocity_scaled_lookahead_dist` 为 `true` 时的最大 lookahead 距离（m）阈值。 |
| `lookahead_time` | double | 1.5 | 当 `use_velocity_scaled_lookahead_dist` 为 `true` 时，用于投影速度的时间（s）。也称为 lookahead gain。 |
| `rotate_to_heading_angular_vel` | double | 1.8 | 若 `use_rotate_to_heading` 为 `true`，使用的角速度。 |
| `use_velocity_scaled_lookahead_dist` | bool | false | 是否使用速度缩放的 lookahead 距离，而非固定 `lookahead_distance`。 |
| `min_approach_linear_velocity` | double | 0.05 | 接近目标时应用的最小速度（m/s）阈值，以确保仍有进展。必须 `> 0.01`。 |
| `approach_velocity_scaling_dist` | double | 0.6 | 路径剩余距离低于该值（m）时开始减速。应小于 costmap 宽度的一半。 |
| `use_collision_detection` | bool | true | 是否启用碰撞检测。 |
| `max_allowed_time_to_collision_up_to_carrot` | double | 1.0 | 当 `use_collision_detection` 为 `true` 时，前向模拟当前速度命令以检查碰撞的时间（s）。在每个模拟步，机器人 footprint 按 costmap 分辨率向前投影。模拟在达到以下任一限制时停止：该时间限制或 carrot 距离。若在任何投影位姿检测到碰撞，机器人将停止。当设置 `min_distance_to_obstacle` 时，该时间限制可能自动延长，以确保在当前速度下能检查最小障碍物距离。Humble 之前，该参数为 `max_allowed_time_to_collision`。 |
| `use_regulated_linear_velocity_scaling` | bool | true | 是否使用路径曲率的 regulated 特性（例如在高曲率路径上减速）。 |
| `use_cost_regulated_linear_velocity_scaling` | bool | true | 是否使用接近障碍物的 regulated 特性（例如在靠近障碍物时减速）。 |
| `cost_scaling_dist` | double | 0.6 | 若启用 `use_cost_regulated_linear_velocity_scaling`，触发线速度缩放的最小障碍物距离。该值应小于或等于 costmap inflation layer 中 `inflation_radius` 的设置，因为 inflation 用于计算与障碍物的距离。 |
| `cost_scaling_gain` | double | 1.0 | 乘性增益，应 <= 1.0，用于在障碍物位于 `cost_scaling_dist` 内时进一步缩放速度。较低值使速度更快下降。 |
| `regulated_linear_scaling_min_radius` | double | 0.90 | 当 `use_regulated_linear_velocity_scaling` 为 `true` 时触发 regulated 特性的转弯半径（m）。记住，更急的转弯半径更小。 |
| `regulated_linear_scaling_min_speed` | double | 0.25 | 任何 regulated 启发式可发送的最小速度（m/s），以确保在高代价、高曲率空间中仍可完成任务。必须 `> 0.1`。 |
| `use_fixed_curvature_lookahead` | bool | false | 是否使用固定 lookahead 距离计算曲率。由于 lookahead 距离可能随速度变化，在大 lookahead 距离下可能引入参考环问题。 |
| `curvature_lookahead_dist` | double | 0.6 | 在路径上向前查看以检测曲率的距离。 |
| `use_rotate_to_heading` | bool | true | 使用全向 planner 时，是否启用旋转至大致航向与目标朝向。建议所有可原地旋转的机器人类型启用。 |
| `allow_reversing` | bool | false | 当规划路径涉及倒车（由朝向 cusp 表示）时，允许机器人倒车。smac_planner 的变体支持倒车。详见 [Smac Planner](16_configuring-smac-planner.md)。 |
| `rotate_to_heading_min_angle` | double | 0.785 | 若 `use_rotate_to_heading` 为 `true`，路径朝向与机器人起始朝向之差（rad）超过该值时触发原地旋转。 |
| `use_cancel_deceleration` | bool | false | 目标取消时是否使用减速。 |
| `cancel_deceleration` | double | 3.2 | 目标取消时应用的线减速度（m/s²）。 |
| `interpolate_curvature_after_goal` | bool | false | 在目标之后插值一个专门用于曲率计算的 carrot（以避免路径末端振荡）。可视化时，它将类似 `/lookahead_point` 发布到 `/curvature_lookahead_point` 话题。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |
| `min_distance_to_obstacle` | double | -1.0 | 沿轨迹允许机器人与障碍物保持的最短距离。设为 <= 0.0 以禁用。其上限为所选 lookahead 距离的最大值。 |
| `use_dynamic_window` | bool | false | 是否使用 Dynamic Window Pure Pursuit（DWPP）算法。该算法计算尽可能精确跟踪路径、同时满足速度与加速度约束的命令速度。它会在急转弯处自动减速而无需手动调参，减少路径跟踪误差。Fumiya Ohnishi and Masaki Takahashi, “Dynamic Window Pure Pursuit for Robot Path Tracking Considering Velocity and Acceleration Constraints”, the 19th International Conference on Intelligent Autonomous Systems (IAS-19), 2025. |
| `allow_obstacle_checking_beyond_goal` | bool | false | 是否继续对超过目标位置、直至 `min_distance_to_obstacle` 的区域进行障碍物检查。启用后，沿投影轨迹位于目标之外的障碍物可能阻止运动。当目标位姿靠近障碍物或必须在最终路径位姿之外强制安全裕度时，这可能有用。例如在受限环境中，用户可能希望障碍物检查略微超过目标继续，以避免接近紧挨目标之外的障碍物。需要启用 `use_velocity_scaled_lookahead_dist` 且 `min_distance_to_obstacle` > 0.0。 |

> **注意**
>
> `use_rotate_to_heading` 与 `allow_reversing` 不能同时设为 `true`，否则会出现歧义情况。

> **注意**
>
> 需要 `use_fixed_curvature_lookahead` 为 `true`。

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
      plugin: "nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController"
      max_linear_vel: 0.5
      min_linear_vel: -0.5
      max_angular_vel: 2.5
      min_angular_vel: -2.5
      max_linear_accel: 2.5
      max_linear_decel: -2.5
      max_angular_accel: 3.2
      max_angular_decel: -3.2
      lookahead_dist: 0.6
      min_lookahead_dist: 0.3
      max_lookahead_dist: 0.9
      lookahead_time: 1.5
      rotate_to_heading_angular_vel: 1.8
      use_velocity_scaled_lookahead_dist: false
      min_approach_linear_velocity: 0.05
      approach_velocity_scaling_dist: 0.6
      use_collision_detection: true
      max_allowed_time_to_collision_up_to_carrot: 1.0
      use_regulated_linear_velocity_scaling: true
      use_fixed_curvature_lookahead: false
      curvature_lookahead_dist: 0.25
      use_cost_regulated_linear_velocity_scaling: false
      cost_scaling_dist: 0.3
      cost_scaling_gain: 1.0
      regulated_linear_scaling_min_radius: 0.9
      regulated_linear_scaling_min_speed: 0.25
      use_rotate_to_heading: true
      allow_reversing: false
      rotate_to_heading_min_angle: 0.785
      min_distance_to_obstacle: 0.0
      use_dynamic_window: false
      allow_obstacle_checking_beyond_goal: false

```
