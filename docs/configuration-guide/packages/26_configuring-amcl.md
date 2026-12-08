# AMCL（自适应蒙特卡洛定位）

> 原文：[AMCL](https://docs.nav2.org/configuration/packages/configuring-amcl.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_amcl)。

AMCL 实现了在静态地图上、使用自适应蒙特卡洛定位器对机器人进行定位的服务器。

## 参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `alpha1` | double | 0.2 | 里程计旋转估计中，由旋转引起的预期过程噪声。 |
| `alpha2` | double | 0.2 | 里程计旋转估计中，由平移引起的预期过程噪声。 |
| `alpha3` | double | 0.2 | 里程计平移估计中，由平移引起的预期过程噪声。 |
| `alpha4` | double | 0.2 | 里程计平移估计中，由旋转引起的预期过程噪声。 |
| `alpha5` | double | 0.2 | 仅用于全向模型：平移噪声。 |
| `base_frame_id` | string | `"base_footprint"` | 机器人基座坐标系。 |
| `beam_skip_distance` | double | 0.5 | 在似然场模型中，忽略大多数粒子不一致的激光束。考虑跳过的最大距离（m）。 |
| `beam_skip_error_threshold` | double | 0.9 | 与地图不匹配的光束比例超过该阈值时，因收敛不佳而强制完整更新的比例。 |
| `beam_skip_threshold` | double | 0.3 | 触发跳过所需的光束比例。 |
| `do_beamskip` | bool | False | 是否在似然场模型中启用 beam skipping。 |
| `global_frame_id` | string | `"map"` | 定位系统发布的坐标系名称。 |
| `lambda_short` | double | 0.1 | 模型中 `z_short` 部分的指数衰减参数。 |
| `laser_likelihood_max_dist` | double | 2.0 | 在似然场模型中，对地图进行障碍物膨胀的最大距离。 |
| `laser_max_range` | double | 100.0 | 考虑的最大扫描距离，-1.0 表示使用激光报告的最大距离。 |
| `laser_min_range` | double | -1.0 | 考虑的最小扫描距离，-1.0 表示使用激光报告的最小距离。 |
| `laser_model_type` | string | `"likelihood_field"` | 使用的模型：`beam`、`likelihood_field` 或 `likelihood_field_prob`。与 `likelihood_field` 相同，但在启用时包含 beamskip 功能。 |
| `set_initial_pose` | bool | False | 使 AMCL 从 `initial_pose*` 参数设置初始位姿，而非等待 `initial_pose` 消息。 |
| `initial_pose` | Pose2D | {x: 0.0, y: 0.0, z: 0.0, yaw: 0.0} | 机器人在全局坐标系中的初始位姿（x、y、z 单位为米，yaw 为弧度）。 |
| `max_beams` | int | 60 | 每次滤波更新时使用的均匀间隔光束数量。 |
| `max_particles` | int | 2000 | 允许的最大粒子数。 |
| `min_particles` | int | 500 | 允许的最小粒子数。 |
| `odom_frame_id` | string | `"odom"` | 用于里程计的坐标系。 |
| `pf_err` | double | 0.05 | 粒子滤波器种群误差。 |
| `pf_z` | double | 0.99 | 粒子滤波器种群密度。2.33 对应 99% 分位数。 |
| `random_seed` | int | -1 | 粒子滤波器 RNG 的种子。<br>`random_seed >= 0`：使用给定值播种 RNG（可重复运行）。<br>`random_seed < 0`（默认）：从时间播种 RNG（保留历史行为）。 |
| `recovery_alpha_fast` | double | 0.0 | 快速平均权重滤波器的指数衰减率，用于决定何时通过添加随机位姿进行恢复。建议值约为 0.1。 |
| `recovery_alpha_slow` | double | 0.0 | 慢速平均权重滤波器的指数衰减率，用于决定何时通过添加随机位姿进行恢复。建议值约为 0.001。 |
| `resample_interval` | int | 1 | 重采样前所需的滤波更新次数。 |
| `robot_model_type` | string | `"nav2_amcl::DifferentialMotionModel"` | 插件类的完全限定类型。选项为 `"nav2_amcl::DifferentialMotionModel"` 和 `"nav2_amcl::OmniMotionModel"`。用户也可提供自定义运动模型插件类型。<br>**Galactic 及更早版本说明：** 模型通过字符串键选择（有效选项：`"differential"`、`"omnidirectional"`），而非插件。 |
| `save_pose_rate` | double | 0.5 | 将最后估计位姿和协方差存储到参数服务器（变量 `~initial_pose_*` 和 `~initial_cov_*`）的最大速率（Hz）。该保存位姿将在后续运行中用于初始化滤波器（-1.0 表示禁用）。 |
| `sigma_hit` | double | 0.2 | 模型中 `z_hit` 部分所用高斯模型的标准差。 |
| `tf_broadcast` | bool | True | 设为 false 可阻止 amcl 发布全局坐标系与里程计坐标系之间的变换。 |
| `transform_tolerance` | double | 1.0 | 发布变换的向后时间戳偏移，表示该变换在未来一段时间内有效。 |
| `introspection_mode` | string | `"disabled"` | 服务和 action 的内省模式。选项：`"disabled"`、`"metadata"`、`"contents"`。 |
| `update_min_a` | double | 0.2 | 执行滤波更新前所需的旋转运动量。 |
| `update_min_d` | double | 0.25 | 执行滤波更新前所需的平移运动量。 |
| `z_hit` | double | 0.5 | 模型中 `z_hit` 部分的混合权重，所有使用的 z 权重之和必须为 1。Beam 模型使用全部 4 个，似然场模型使用 `z_hit` 和 `z_rand`。 |
| `z_max` | double | 0.05 | 模型中 `z_max` 部分的混合权重，所有使用的 z 权重之和必须为 1。Beam 模型使用全部 4 个，似然场模型使用 `z_hit` 和 `z_rand`。 |
| `z_rand` | double | 0.5 | 模型中 `z_rand` 部分的混合权重，所有使用的 z 权重之和必须为 1。Beam 模型使用全部 4 个，似然场模型使用 `z_hit` 和 `z_rand`。 |
| `z_short` | double | 0.005 | 模型中 `z_short` 部分的混合权重，所有使用的 z 权重之和必须为 1。Beam 模型使用全部 4 个，似然场模型使用 `z_hit` 和 `z_rand`。 |
| `always_reset_initial_pose` | bool | False | 要求 reset 时 AMCL 必须通过 topic 或 `initial_pose*` 参数（配合 `set_initial_pose: true`）提供初始位姿。否则默认 AMCL 将使用最后已知位姿初始化。 |
| `scan_topic` | string | scan | 订阅的激光扫描 topic。 |
| `map_topic` | string | map | 订阅的地图 topic。 |
| `first_map_only` | bool | False | 允许 AMCL 在 `map_topic` 上多次接受地图。在使用 map_server 的 LoadMap 服务时尤其有用。Humble 之前该参数为 `first_map_only_`。 |
| `bond_heartbeat_period` | double | 0.25 | 生命周期节点 bond 机制在 `/bond` topic 上的发布周期。小于或等于 0.0 时禁用。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

## 示例

```
amcl:
  ros__parameters:
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_footprint"
    introspection_mode: "disabled"
    beam_skip_distance: 0.5
    beam_skip_error_threshold: 0.9
    beam_skip_threshold: 0.3
    do_beamskip: false
    global_frame_id: "map"
    lambda_short: 0.1
    laser_likelihood_max_dist: 2.0
    laser_max_range: 100.0
    laser_min_range: -1.0
    laser_model_type: "likelihood_field"
    max_beams: 60
    max_particles: 2000
    min_particles: 500
    odom_frame_id: "odom"
    pf_err: 0.05
    pf_z: 0.99
    random_seed: -1
    recovery_alpha_fast: 0.0
    recovery_alpha_slow: 0.0
    resample_interval: 1
    robot_model_type: "nav2_amcl::DifferentialMotionModel"
    save_pose_rate: 0.5
    sigma_hit: 0.2
    tf_broadcast: true
    transform_tolerance: 1.0
    update_min_a: 0.2
    update_min_d: 0.25
    z_hit: 0.5
    z_max: 0.05
    z_rand: 0.5
    z_short: 0.05
    scan_topic: scan
    map_topic: map
    set_initial_pose: false
    always_reset_initial_pose: false
    first_map_only: false
    initial_pose:
      x: 0.0
      y: 0.0
      z: 0.0
      yaw: 0.0

```
