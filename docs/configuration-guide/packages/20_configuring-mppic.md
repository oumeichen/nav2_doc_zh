# 配置 Model Predictive Path Integral Controller（Configuring Model Predictive Path Integral Controller）

> 原文：[Model Predictive Path Integral Controller](https://docs.nav2.org/configuration/packages/configuring-mppic.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_mppi_controller)。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/controller_plugins/mppi_controller/assets/mppi_demo.gif" alt="mppi_demo.gif" width="800">

</p>

MPPI Controller 实现了 [Model Predictive Path Integral Controller](https://ieeexplore.ieee.org/document/7487277)。新的 Nav2 MPPI Controller 是一种 predictive controller——TEB 与纯路径跟踪 MPC controller 的继任者。它使用基于采样的方法选择最优轨迹，在 successive iterations 之间优化。它包含基于 plugin 的目标函数，可定制与扩展以实现各种行为与行为属性。

它目前适用于 Differential、Omnidirectional 与 Ackermann 机器人。在普通 Intel 处理器（4 代 i5）上测得运行频率为 100+ Hz。

MPPI 算法是 MPC 变体，通过迭代方法为机器人找到控制速度。使用上一时间步的最优控制解与机器人当前状态，应用从高斯分布随机采样的扰动。这些加噪控制被前向模拟，在机器人运动模型内生成一组轨迹。接下来，使用一组基于 plugin 的 critic 函数对这些轨迹评分以找到 batch 中最优轨迹。输出分数用于通过 soft max 函数设置最优控制。该过程重复若干次并返回收敛解。该解随后作为下一时间步初始控制的基础。

这一工作的有力结果是能够利用不要求凸性或可微的目标函数，为设计者提供更大的行为灵活性。

更多信息见该包的 `README`。

## MPPI 参数（MPPI Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `motion_model` | string | "diff_drive" | 用于轨迹规划的目标 motion model 插件。必须在对应命名空间中指定插件类型。 |
| `<motion_model>`.plugin | string | N/A | 用于 MPPI planner 运动模型约束的插件。支持的 motion model 插件包括 "mppi::DiffDriveMotionModel"、"mppi::OmniMotionModel" 与 "mppi::AckermannMotionModel"，分别用于差速驱动、全向与 Ackermann 机器人。 |
| `critics` | string vector | N/A | 要使用的 critic 插件函数向量，不含 `mppi::critic::` 命名空间（加载时会自动添加）。 |
| `iteration_count` | int | 1 | MPPI 算法中的迭代次数。建议保持为 1，而优先使用更大的 batch size。 |
| `batch_size` | int | 1000 | 在给定迭代中，从当前最优控制序列随机采样的候选轨迹数量。1000 @ 50 Hz 或 2000 @ 30 Hz 似乎能产生良好结果。 |
| `time_steps` | int | 56 | 候选轨迹中的时间步（点）数量。 |
| `model_dt` | double | 0.05 | 每个时间步 `dt` 的时长（秒）。`time_steps * model_dt` 为 prediction horizon。 |
| `model_delay_vx` | double | 0.0 | 执行器延迟（秒）。rollout 将控制序列平移 `round(model_delay_vx / model_dt)` 步，并在延迟窗口内重放最近发布的命令。 |
| `model_delay_vy` | double | 0.0 | 与 `model_delay_vx` 相同，用于 vy 轴（仅 holonomic）。 |
| `model_delay_wx` | double | 0.0 | 与 `model_delay_vx` 相同，用于 wz 轴。 |
| `vx_std` | double | 0.2 | Vx 的采样标准差。 |
| `vy_std` | double | 0.2 | Vy 的采样标准差。 |
| `wz_std` | double | 0.2 | Wz（角速度）的采样标准差。 |
| `vx_max` | double | 0.5 | 目标最大前进速度（m/s）。 |
| `vy_max` | double | 0.5 | 若使用 `Omni` motion model，目标最大横向速度（m/s）。 |
| `vx_min` | double | -0.35 | 最大倒车速度（m/s）。 |
| `wz_max` | double | 1.9 | 最大旋转速度（rad/s）。 |
| `ax_max` | double | 3.0 | 最大前进加速度（m/s²）。 |
| `ay_min` | double | -3.0 | 若使用 `Omni` motion model，任一方向的最小横向加速度（m/s²）。 |
| `ay_max` | double | 3.0 | 若使用 `Omni` motion model，任一方向的最大横向加速度（m/s²）。 |
| `ax_min` | double | -3.0 | 沿 X 轴的最大减速度（m/s²）。 |
| `az_max` | double | 3.5 | 最大角加速度（rad/s²）。 |
| `temperature` | double | 0.3 | 按代价选择轨迹的 selective 程度（该值越接近 0，越“重视”代价更低的控制）；0 表示使用代价最低的控制，极大值将导致仅对所有轨迹取均值而不考虑代价。 |
| `gamma` | double | 0.015 | 平滑性（高）与低能耗（低）之间的权衡。这是复杂参数，通常无需更改默认值。详见 “Information Theoretic Model Predictive Control: Theory and Applications to Autonomous Driving” 第 3D-2 节。 |
| `clamp_raw_controls` | double | false | 是否对 raw controls 应用加速度限制。当 MPPI 输出命令过于 noisy 时（尤其 `time_steps` 较高时）设为 `true`。若 `ax_max` 与 `ax_min` 非常不对称，可能引发问题。 |
| `visualize` | bool | false | 是否发布用于可视化与 critic 统计的调试轨迹。启用后，候选轨迹按代价着色（绿到红渐变，碰撞为品红），并在 `~/critics_stats` 话题发布 `nav2_msgs::msg::CriticsStats` 消息。这可能显著降低 controller 速度（例如 30 Hz 下每帧 1000 batch × 56 点数据量很大）。 |
| `critic_index_to_visualize` | int | 0 | 当 `visualize` 为 true 时，选择要可视化配色方案的 critic。`0` 显示所有 critic 的总代价，`1..N` 按 `critics` 参数列表顺序选择单个 critic，用于在 rviz 中发布 Marker 消息。 |
| `publish_optimal_trajectory` | bool | false | 是否发布 MPC 计算的最优轨迹（位姿、速度、via point 时间戳）用于可视化、调试，或供底层控制系统和/或碰撞 avoidance 系统注入，使其感知未来速度命令和/或位姿。 |
| `retry_attempt_limit` | int | 1 | 在报告完全失败前，失败时寻找可行轨迹的 soft-reset 尝试次数。 |
| `reset_period` | double | 1.0 | 重置 optimizer 所需的不活动时间（仅 Humble，因 backport ABI 策略）。 |
| `regenerate_noises` | bool | false | 每次迭代是否重新生成噪声，或使用初始化与 reset 时计算的单一噪声分布。实践中，由于轨迹是从正态分布随机采样，这样效果良好，并减少运行时因线程唤醒重采样正态分布带来的 compute jitter。 |
| `sgf_order` | int | 2 | 用于平滑最优控制序列的 Savitzky-Golay filter（SGF）阶数。必须为 `1`（1 阶）或 `2`（2 阶）。建议使用二阶；一阶可能 oversmooth，难以通过 tight 情况，但好处是更平滑。 |
| `publish_critics_stats` | bool | false | 是否发布各 critic 性能统计。启用后发布 `nav2_msgs::msg::CriticsStats` 消息，包含 critic 名称、是否改变代价，以及各 critic 为所有轨迹样本增加的代价总和。对调试与调优 critic 行为有用，但不应在常规运行中启用。 |
| `open_loop` | bool | false | MPPI 初始状态估计使用上次命令速度还是里程计。启用时使用上次命令速度进行 MPPI 初始状态估计。 |
| `TrajectoryValidator.plugin` | string | "mppi::DefaultOptimalTrajectoryValidator" | 用于验证最终最优轨迹的插件。 |

### 轨迹可视化（Trajectory Visualization）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `trajectory_step` | int | 5 | 可视化轨迹之间的步长，用于对候选轨迹池降采样。 |
| `time_step` | int | 3 | 可视化轨迹上各点之间的步长，用于对轨迹密度降采样。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

### AckermannMotionModel

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `<motion_model>`.min_turning_r | double | 0.2 | 车辆平台可能的最小转弯半径（m）。仅当 `<motion_model>`.plugin 设为 "mppi::AckermannMotionModel" 时使用。 |

### Default Optimal Trajectory Validator（默认最优轨迹验证器）

该 validator 检查最终最优轨迹是否有效且不与障碍物碰撞。可创建其他 validator 插件以支持不同特性，例如对偏离路径最大偏差的约束、碰撞裕度、进展等。动态与运动学约束无需检查，因为轨迹保证在运动模型约束内。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `collision_lookahead_time` | double | 2.0 | 验证轨迹时向前查看潜在碰撞的时间（秒）。 |
| `consider_footprint` | bool | false | 验证轨迹时是否考虑机器人 footprint。否则将使用圆形机器人中心点代价。 |

### Constraint Critic（约束 Critic）

该 critic 惩罚超出设定动态或运动学约束分量的轨迹。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 4.0 | 应用于 critic 项的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |

### Goal Angle Critic（目标角度 Critic）

该 critic 在合理接近目标时，激励导航以达到目标位姿角度。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 3.0 | 应用于 critic 项的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |
| `threshold_to_consider` | double | 0.5 | 机器人与目标之间超过该距离（m）时才考虑角度目标代价。 |
| `symmetric_yaw_tolerance` | bool | false | 启用对称目标朝向接受。启用后，critic 偏好以目标朝向或目标朝向 + 180° 接近目标的轨迹。这对对称机器人（例如两端都有传感器的差速驱动）有用，可同等地前向或后向导航，且不关心最终朝向（即由 MPPI 决定）。启用后，critic 使用到两种目标朝向的最小距离，降低从后方接近的代价惩罚。详见 [Tuning Guide](../../tuning/index.html#tuning)。 |

### Goal Critic（目标 Critic）

该 critic 在合理接近目标时，激励在空间上向目标导航。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 5.0 | 应用于 critic 项的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |
| `threshold_to_consider` | double | 1.4 | 机器人与目标之间超过该距离（m）时才考虑目标距离代价。建议初始设为与 prediction horizon 相同，以便与 path follower critic 干净交接。 |

### Obstacles Critic（障碍物 Critic）

该 critic 使用圆形机器人点检查或完整 SE2 footprint 检查（基于与障碍物的距离），激励远离障碍物并避免临界碰撞。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `critical_weight` | double | 20.0 | 对距离 `collision_margin_distance` 内近碰撞施加的 critic 权重，仅作为虚拟扩大 footprint 以防止近碰撞的方法。不应一般性地影响远离临界碰撞的避障。 |
| `repulsion_weight` | double | 1.5 | 对一般偏好较低代价空间路线的 critic 权重。与 critical 项分离，以便在动态场景中微调避障行为与路径对齐，而不影响可能直接导致近碰撞的动作。在障碍物 `inflation_radius` 距离内应用。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |
| `consider_footprint` | bool | false | 是否使用点代价（若机器人为圆形或计算能力低）或计算 SE2 footprint 代价。 |
| `collision_cost` | double | 100000.0 | 轨迹中真实碰撞应用的代价。 |
| `collision_margin_distance` | double | 0.10 | 距碰撞应用严重惩罚的裕度距离（m），类似 footprint inflation。0.05–0.2 合理。注意它会强烈影响 controller 不进入比此更窄的空间，因此应设为低于机器人预期需要通过的最窄宽度。 |
| `near_goal_distance` | double | 0.50 | 接近目标时停止应用 preferential obstacle 项的距离（m），使机器人在靠近障碍物时仍能平滑收敛至目标位姿。 |
| `cost_scaling_factor` | double | 10.0 | inflation 半径上的指数衰减因子。应与 inflation layer 相同（仅 Humble）。 |
| `inflation_radius` | double | 0.55 | 围绕 lethal 障碍物膨胀 costmap 的半径。应与 inflation layer 相同（仅 Humble）。 |
| `inflation_layer_name` | string | "" | inflation layer 名称。若为空，使用 costmap 中最后一个 inflation layer。若有多个 inflation layer，可能需要指定要使用的 layer 名称。 |

### Cost Critic（代价 Critic）

该 critic 使用 costmap 值，通过圆形机器人点检查或完整 SE2 footprint 检查，激励远离障碍物并避免临界碰撞。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 3.81 | 应用于 critic 的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |
| `consider_footprint` | bool | false | 是否使用点代价（若机器人为圆形或计算能力低）或计算 SE2 footprint 代价。 |
| `collision_cost` | double | 1000000.0 | 轨迹中真实碰撞应用的代价。 |
| `near_collision_cost` | int | 253 | 设置避障最大接近度的 costmap 代价值。 |
| `critical_cost` | double | 300.0 | 对代价高于 `near_collision_cost` 的位姿应用的代价。 |
| `near_goal_distance` | double | 0.50 | 接近目标时停止应用 preferential obstacle 项的距离（m），使机器人在靠近障碍物时仍能平滑收敛至目标位姿。 |
| `inflation_layer_name` | string | "" | inflation layer 名称。若为空，使用 costmap 中最后一个 inflation layer。若有多个 inflation layer，可能需要指定要使用的 layer 名称。 |
| `trajectory_point_step` | int | 2 | critic 评估轨迹时采用的步长。由于轨迹非常密集，无需评估每一点，否则计算代价高。 |

### Path Align Critic（路径对齐 Critic）

该 critic 在相关时激励与全局路径对齐。它不实现路径跟踪行为。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 10.0 | 应用于 critic 项的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |
| `threshold_to_consider` | double | 0.5 | 机器人与目标之间超过该距离（m）时停止考虑路径对齐，让 goal critics 接管。 |
| `offset_from_furthest` | int | 20 | 检查候选轨迹是否已沿路径足够远以应用 alignment critic。这确保仅在真正跟踪路径时才考虑路径对齐，防止 awkward 初始化动作阻止机器人离开路径以获得合适航向。 |
| `max_path_occupancy_ratio` | double | 0.07 | 路径被占用比例超过该值时不再考虑此 critic，让 obstacle 与 path follow critics 在动态物体存在时仍能沿路径意图避障。0–1 表示 0–100%。 |
| `use_path_orientations` | bool | false | 路径对齐时是否考虑路径朝向，与可行 smac planner 配对时有用，以仅在 smac planner 请求的位置/方向激励方向变化。若希望机器人在 controller 认为合适处偏离并反转方向，保持 false。若计划不含朝向信息（如 navfn），保持 false。 |
| `trajectory_point_step` | int | 4 | critic 评估轨迹时采用的步长。由于轨迹非常密集，无需评估每一点，否则计算代价高。 |

### Path Angle Critic（路径角度 Critic）

该 critic 惩罚与路径相对角度较大的轨迹。这有助于机器人在 accumulated angular error 较大时进行急转弯。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 2.2 | 应用于 critic 项的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |
| `threshold_to_consider` | double | 0.5 | 机器人与目标之间超过该距离（m）时停止考虑路径角度，让 goal critics 接管。 |
| `offset_from_furthest` | int | 20 | 任意轨迹达到的最远路径点之后，用于计算相对路径角度的路径点数量。 |
| `max_angle_to_furthest` | double | 0.785398 | 机器人与目标之间超过该角度距离（rad）时开始考虑 path angle 代价。 |
| `mode` | int | 0 | path angle critic 操作模式枚举，取决于路径输入类型与行为需求。0：Forward Preference，惩罚相对机器人朝向较大的路径角度以激励转向路径。1：No directional preference，当不偏好特定行进方向时，惩罚相对机器人朝向或其镜像朝向（如倒车）中较小者较大的路径角度。2：Consider feasible path orientation，使用可行路径（路径点含朝向信息，如 Smac Planners）时，考虑路径请求的行进方向，使机器人按请求方向沿路径 penalize 路径角度。 |

### Path Follow Critic（路径跟踪 Critic）

该 critic 激励沿路径取得进展。这是驱动机器人沿路径前进的因素。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 5.0 | 应用于 critic 项的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |
| `threshold_to_consider` | double | 1.4 | 机器人与目标之间超过该距离（m）时停止考虑路径跟踪，让 goal critics 接管。建议初始设为与 prediction horizon 相同，以便与 goal critic 干净交接。 |
| `offset_from_furthest` | int | 6 | 任意轨迹达到的最远路径点之后，用于驱动相对路径跟踪的路径点数量。 |

### Prefer Forward Critic（偏好前进 Critic）

该 critic 激励前进方向运动，而非倒车。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 5.0 | 应用于 critic 项的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |
| `threshold_to_consider` | double | 0.5 | 机器人与目标之间超过该距离（m）时停止考虑偏好前进，让 goal critics 接管。 |

### Twirling Critic（旋转 Critic）

该 critic 惩罚 holonomic 车辆不必要的“twisting”。它对旋转角添加约束以保持一致。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 10.0 | 应用于 critic 项的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |

### Velocity Deadband Critic（速度死区 Critic）

该 critic 惩罚低于 deadband 阈值的速度，有助于缓解某些平台的硬件限制。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cost_weight` | double | 35.0 | 应用于 critic 项的权重。 |
| `cost_power` | int | 1 | 应用于该项的幂次。 |
| `deadband_velocities` | array of double | [0.05, 0.05, 0.05] | deadband 速度数组 [vx, vz, wz]。全零数组表示 critic 不采取行动。 |

## 示例（Example）

```
controller_server:
  ros__parameters:
    controller_frequency: 30.0
    FollowPath:
      plugin: "nav2_mppi_controller::MPPIController"
      time_steps: 56
      model_dt: 0.05
      batch_size: 2000
      vx_std: 0.2
      vy_std: 0.2
      wz_std: 0.4
      vx_max: 0.5
      vx_min: -0.35
      vy_max: 0.5
      wz_max: 1.9
      ax_max: 3.0
      ax_min: -3.0
      ay_min: -3.0
      ay_max: 3.0
      az_max: 3.5
      iteration_count: 1
      temperature: 0.3
      gamma: 0.015
      motion_model: "diff_drive"
      diff_drive:
        plugin: "mppi::DiffDriveMotionModel"
      visualize: false
      critic_index_to_visualize: 0
      reset_period: 1.0 # (only in Humble)
      regenerate_noises: false
      sgf_order: 2
      TrajectoryVisualizer:
        trajectory_step: 5
        time_step: 3
      TrajectoryValidator:
        plugin: "mppi::DefaultOptimalTrajectoryValidator"
        collision_lookahead_time: 2.0
        consider_footprint: false
      critics: ["ConstraintCritic", "CostCritic", "GoalCritic", "GoalAngleCritic", "PathAlignCritic", "PathFollowCritic", "PathAngleCritic", "PreferForwardCritic"]
      ConstraintCritic:
        enabled: true
        cost_power: 1
        cost_weight: 4.0
      GoalCritic:
        enabled: true
        cost_power: 1
        cost_weight: 5.0
        threshold_to_consider: 1.4
      GoalAngleCritic:
        enabled: true
        cost_power: 1
        cost_weight: 3.0
        threshold_to_consider: 0.5
      PreferForwardCritic:
        enabled: true
        cost_power: 1
        cost_weight: 5.0
        threshold_to_consider: 0.5
      # ObstaclesCritic:
      #   enabled: true
      #   cost_power: 1
      #   repulsion_weight: 1.5
      #   critical_weight: 20.0
      #   consider_footprint: false
      #   collision_cost: 10000.0
      #   collision_margin_distance: 0.1
      #   near_goal_distance: 0.5
      #   inflation_radius: 0.55 # (only in Humble)
      #   cost_scaling_factor: 10.0 # (only in Humble)
      CostCritic:
        enabled: true
        cost_power: 1
        cost_weight: 3.81
        critical_cost: 300.0
        consider_footprint: true
        collision_cost: 1000000.0
        near_goal_distance: 1.0
        trajectory_point_step: 2
      PathAlignCritic:
        enabled: true
        cost_power: 1
        cost_weight: 14.0
        max_path_occupancy_ratio: 0.05
        trajectory_point_step: 4
        threshold_to_consider: 0.5
        offset_from_furthest: 20
        use_path_orientations: false
      PathFollowCritic:
        enabled: true
        cost_power: 1
        cost_weight: 5.0
        offset_from_furthest: 5
        threshold_to_consider: 1.4
      PathAngleCritic:
        enabled: true
        cost_power: 1
        cost_weight: 2.0
        offset_from_furthest: 4
        threshold_to_consider: 0.5
        max_angle_to_furthest: 1.0
        mode: 0
      # VelocityDeadbandCritic:
      #   enabled: true
      #   cost_power: 1
      #   cost_weight: 35.0
      #   deadband_velocities: [0.05, 0.05, 0.05]
      # TwirlingCritic:
      #   enabled: true
      #   twirling_cost_power: 1
      #   twirling_cost_weight: 10.0

```

## 用户须知（Notes to Users）

### 一般建议（General Words of Wisdom）

`model_dt` 参数通常应设为控制频率的周期。若控制频率为 20 Hz，应为 `0.05`。也可以设得更低，但不要更大。

使用 `visualize` 可视化轨迹会消耗计算资源来回推轨迹用于可视化，因此会减慢计算。部署运行时不建议设为 `true`，但调优系统时是有用的调试工具，请谨慎使用。30 Hz 下可视化 2000 batch @ 56 点数据量很大。

最常需要调整的参数可能是速度曲线（`vx_max`、`vx_min`、`wz_max`，holonomic 时还有 `vy_max`）以及对应车辆类型的 `motion_model`。明智的做法是使路径 plan 的 `prune_distance` 与最大速度和 prediction horizon 成比例。唯一可能需要针对你的设置深入调整的参数是 Obstacle critics 的 `repulsion_weight`，因为其调优与 inflation layer 半径成比例。半径越大，由于惩罚形式（如 `inflation_radius - min_dist_to_obstacle`），`repulsion_weight` 应相应减小。若惩罚过高，机器人进入 cost-space 时会显著减速，或在狭窄走廊中抖动。值得注意的是（但通常不必更改），若 `consider_footprint = true`，Obstacle critic 可能使用完整 footprint 信息，但计算成本更高。

低加速度时请仔细调 std。若角速度抖动明显，减小其 std。若机器人达不到全速，增大 std 以探索更多空间。使用低加速度时，还要注意里程计发布频率至少不低于控制频率（理想情况下高得多），以充分利用加速度限制。

否则，参数已由 Nav2 团队仔细预调，应给出不错的起点，你通常只需针对特定期望行为做轻度 retune（若有必要）。变化 costmap 参数或最大速度是需要最多关注的操作，如下所述。

### Prediction Horizon、Costmap 尺寸与 Offset（Prediction Horizon, Costmap Sizing, and Offsets）

作为 predictive planner，最大速度、prediction 时间、std 采样与 costmap 尺寸之间存在关系，调优应用时应牢记。若 controller server costmap 设为 3.0 m，意味着机器人在中心时，两侧各有 1.5 m 信息。当以最大速度（`vx_max`）预测时，若 prediction horizon（`time_steps * model_dt`）大于此值，机器人最大速度与行为将被 costmap 人为限制。例如，若以 0.5 m/s 最大速度向前预测 3 秒（60 步 @ 每步 0.05 s），最小 costmap 半径为 1.5 m——即总宽度 3 m。机器人速度越快，velocity sampling 标准差应越高，以有效探索速度空间。

同样适用于 Path Follow 与 Align 的 furthest offset。在同一示例中，若可考虑的 furthest point 已在 costmap 边缘，则 further offset 会被截断，因为它们不可用。因此选择这些参数时，应确保在最大 prediction horizon 与期望最大速度下，理论 offset 能在所选 costmap 设置上存在。将 path follower + goal critics 的 consideration threshold 设为与 prediction horizon 相同，可确保它们之间干净交接，否则 path follower 在到达最终目标位姿时会略微减速，因为其 marker 不同。

Path Follow critic 不能驱动超过 rolling costmap 上可用路径可投影距离的速度。Path Align critic 的 `offset_from_furthest` 表示跟踪路径时轨迹经过的路径点数量。若设得过低（如 5），可能在机器人刚开始路径跟踪时触发，导致次优行为与局部极小值。若相对路径分辨率与 costmap 尺寸设得过高（如 50），critic 可能永不触发或仅在全速时触发。此处需要平衡。将该值设为最大速度投影距离的约 30% 较好（例如 planner 每 2.5 cm 一个点，1.5 m 局部 costmap 半径可放 60 个点。若最大速度 0.5 m/s、prediction 3 s，则 20 点表示 prediction horizon 投影到路径上的最大速度的 33%）。若有疑问，`prediction_horizon_s * max_speed / path_resolution / 3.0` 是良好 baseline。

### 障碍物、Inflation Layer 与路径跟踪（Obstacle, Inflation Layer, and Path Following）

costmap 配置与 Obstacle critic 配置之间也存在关系。若 Obstacle critic 与 costmap 参数（inflation radius、scale）调优不佳，可能导致机器人为追求略低代价的轨迹而显著摆动，运动更 jerk。在自由空间中，它也可能为尽量停留在小片 0-cost 区域中而做出 awkward 动作，而非进入某些 low-cost 区域的自然运动。最后，若 gain 相对 Path Follow scoring 设得过高以鼓励沿路径移动，当从 free 0-cost 空间开始时，它可能 generally 拒绝进入 costed 空间——因为留在 free space 的 critic 代价，比为沿任务进展而进入 lightly costed 区域更有吸引力。

因此，应注意与 costmap inflation radius 和 scale 一起选择 obstacle critic 权重，以免机器人出现此类问题。推荐调优方法是：首先与 inflation layer 参数一起创建期望的 obstacle critic 行为。值得注意的是，Obstacle critic 将代价转换为与障碍物的距离，因此 inflation 中代价分布的性质并不特别关键。然而，inflation radius 与 scale 将定义 free-space 与 radius 内最低代价值相遇处的代价。因此应考虑跨越该 threshold 时的行为质量。

当你增大或减小 Obstacle 权重时，可能注意到上述行为（例如无法克服从 free 到 non-free 的 threshold）。为克服这些，增大 FollowPath critic 代价以增加 trajectory planner 继续向目标移动的欲望。注意不要过度调整，保持平衡。理想结果是平滑运动，大致在空间中心，与障碍物没有显著近距离交互。它不应完美跟踪路径，输出速度也不应锯齿状抖动。

调优避障行为并与适当路径跟踪惩罚匹配后，调 Path Align critic 以与路径对齐。若设计精确路径对齐行为，可以跳过 obstacle critic 步骤，因为高度调优系统跟踪路径会降低其偏离避障的能力（尽管会减速停止）。将 Obstacle critic 权重调高也能避免近碰撞，但 repulsion weight 对你通常不必要。对想要更动态行为的人，逐步降低 obstacle critic 权重，给 path alignment critic 更多空间，可能有益。若路径由 cost-aware planner（如 Nav2 提供的所有 planner）生成，且路径与障碍物距离令你满意，略降低 Obstacle critic 并配合 Path Alignment critic 会表现良好。不要过度加权 path align critic，以便机器人在场景中偏离路径以绕过动态障碍物或路径规划时未考虑的其他障碍物。何种行为最适合你的应用具有主观性，但已表明 MPPI 可以是精确路径跟踪器，也可以非常流畅地避开动态障碍物，或介于两者之间。默认参数处于总体合理的平衡初始折中区间。
