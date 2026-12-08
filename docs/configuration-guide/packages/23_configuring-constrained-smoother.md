# Constrained Smoother（约束平滑器）

> 原文：[Constrained smoother](https://docs.nav2.org/configuration/packages/configuring-constrained-smoother.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_constrained_smoother)。

这是一个用于 `nav2_smoother` 的平滑器插件，基于 `nav2_smac_planner` 中已弃用的原始平滑器，并由 [RoboTech Vision](https://robotechvision.com/) 完善至可用状态。适用于需要将全局规划路径推离障碍物，以及使用 Reeds-Shepp 运动模型的场景。它基于 Ceres 的大型优化程序，对路径长度、平滑度、与障碍物的距离以及曲率进行联合优化。

**重要提示：** Constrained smoother 使用计算量较大的优化算法，因此建议在周期性截断的路径上使用。[TruncatePathLocal BT 节点](https://docs.nav2.org/configuration/packages/bt-plugins/actions/TruncatePathLocal.html) 可用于获得合适的路径长度，DistanceController BT 节点可用于实现周期性执行。

下图展示了 Constrained Smoother 如何改善输入路径（青色，由旧版 Smac Planner 生成，故意未做最优配置以突出平滑器能力）的质量，提高其平滑度并增大与障碍物的距离。结果路径以绿色标记。注意：由于使用了 TruncatePathLocal，路径末尾的几个位姿未被平滑。

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/smoother_plugins/constrained_smoother/assets/constrained_smoother.png" alt="constrained_smoother.png" width="800">

## Smoother Server 参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `reversing_enabled` | bool | true | 是否检测前进/后退方向及折返点（cusps）。对于未分配朝向的路径应设为 false。 |
| `path_downsampling_factor` | int | 1 | 优化时每隔 n 个路径节点取一个，用于加速。 |
| `path_upsampling_factor` | int | 1 | 细化时的上采样因子。0 表示路径保持下采样（见 `path_downsampling_factor`）；1 表示使用三次贝塞尔曲线将路径上采样回原始粒度；2 及以上表示更多上采样。 |
| `keep_start_orientation` | bool | true | 是否禁止平滑起点朝向。 |
| `keep_goal_orientation` | bool | true | 是否禁止平滑终点朝向。 |
| `minimum_turning_radius` | double | 0.4 | 机器人可执行的最小转弯半径。差速/全向机器人可设为 0.0（或将 `w_curve` 设为 0.0，效果相同）。 |
| `w_curve` | double | 30.0 | 强制满足 `minimum_turning_radius` 的权重。 |
| `w_dist` | double | 0.0 | 将路径约束在原始路径附近的权重，可作为 cost 权重的可选替代。 |
| `w_smooth` | double | 2000000.0 | 最大化路径平滑度的权重。 |
| `w_cost` | double | 0.015 | 使机器人远离碰撞与代价的权重。 |
| `w_cost_cusp_multiplier` | double | 3.0 | 在前进/后退方向切换时使用更高权重的选项，有助于优化器收敛，或在这些问题路段增加额外避障。 |
| `cusp_zone_length` | double | 2.5 | 折返点周围区段的长度，该区内节点使用 `w_cost_cusp_multiplier`（`w_cost` 在区内向折返点逐渐升高，折返点处 costmap 权重等于 `w_cost * w_cost_cusp_multiplier`）。 |
| `cost_check_points` | array of double | [] | 在机器人坐标系中采样 costmap 值的点。格式：`[x1, y1, weight1, x2, y2, weight2, …]`。**重要：** 需要更多优化器迭代次数才能真正改善路径，仅在确实需要时使用（如细长/非对称机器人）。 |
| `optimizer.max_iterations` | int | 100 | 优化器最大迭代次数。 |
| `optimizer.debug_optimizer` | bool | false | 是否打印优化器调试信息。 |
| `optimizer.linear_solver_type` | string | `"SPARSE_NORMAL_CHOLESKY"` | 优化器使用的线性求解器类型。有效值为 `SPARSE_NORMAL_CHOLESKY` 和 `DENSE_QR`。 |
| `optimizer.gradient_tol` | double | 1e-10 | 梯度容差优化终止准则。 |
| `optimizer.fn_tol` | double | 1e-7 | 函数容差优化终止准则。 |
| `optimizer.param_tol` | double | 1e-15 | 参数容差优化终止准则。 |

下图展示了使用 `w_cost_cusp_multiplier`（绿色）相比未使用（紫色）的路径改善效果，原始路径为青色。

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/smoother_plugins/constrained_smoother/assets/w_cost_cusp_multiplier.png" alt="w_cost_cusp_multiplier.png" width="800">

下图展示了如何使用两个 cost check point 提高矩形机器人的代价感知能力。

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/smoother_plugins/constrained_smoother/assets/cost_check_points.png" alt="cost_check_points.png" width="800">

## 示例

```
smoother_server:
  ros__parameters:
    smoother_plugins: ["SmoothPath"]

    SmoothPath:
      plugin: "nav2_constrained_smoother/ConstrainedSmoother"
      reversing_enabled: true       # whether to detect forward/reverse direction and cusps. Should be set to false for paths without orientations assigned
      path_downsampling_factor: 3   # every n-th node of the path is taken. Useful for speed-up
      path_upsampling_factor: 1     # 0 - path remains downsampled, 1 - path is upsampled back to original granularity using cubic bezier, 2... - more upsampling
      keep_start_orientation: true  # whether to prevent the start orientation from being smoothed
      keep_goal_orientation: true   # whether to prevent the gpal orientation from being smoothed
      minimum_turning_radius: 0.40  # minimum turning radius the robot can perform. Can be set to 0.0 (or w_curve can be set to 0.0 with the same effect) for diff-drive/holonomic robots
      w_curve: 0.5                  # weight to enforce minimum_turning_radius
      w_dist: 0.0                   # weight to bind path to original as optional replacement for cost weight
      w_smooth: 3.0e+3              # weight to maximize smoothness of path
      w_cost: 0.000045              # weight to steer robot away from collision and cost

      # Parameters used to improve obstacle avoidance near cusps (forward/reverse movement changes)
      w_cost_cusp_multiplier: 3.0   # option to use higher weight during forward/reverse direction change which is often accompanied with dangerous rotations
      cusp_zone_length: 2.5         # length of the section around cusp in which nodes use w_cost_cusp_multiplier (w_cost rises gradually inside the zone towards the cusp point, whose costmap weight eqals w_cost*w_cost_cusp_multiplier)

      # Points in robot frame to grab costmap values from. Format: [x1, y1, weight1, x2, y2, weight2, ...]
      # IMPORTANT: Requires much higher number of iterations to actually improve the path. Uncomment only if you really need it (highly elongated/asymmetric robots)
      # cost_check_points: [-0.185, 0.0, 1.0]

      optimizer:
        max_iterations: 70            # max iterations of smoother
        debug_optimizer: false        # print debug info
        gradient_tol: 50.0
        fn_tol: 1.0e-15
        param_tol: 1.0e-20

```
