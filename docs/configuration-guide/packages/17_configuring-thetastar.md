# 配置 Theta Star Planner（Configuring Theta Star Planner）

> 原文：[Theta Star Planner](https://docs.nav2.org/configuration/packages/configuring-thetastar.html)  
> 所属：[Configuration Guide](../index.md)

Theta Star Planner 实现了 Theta* 路径规划器，旨在使用 A* 规划任意角度、以线段为重点的路径。

在下方示例中，规划器计算 87.5 m 路径的平均耗时约 46 ms：

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/planners_plugins/thetastar/assets/00-37.png" alt="00-37.png" width="800">

</p>

`<name>` 是为该类型所选 planner 插件 ID。

## 参数（Parameters）

规划器参数如下：

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `<name>`.how_many_corners | int | 8 | 在 4 连通（上下左右）与 8 连通（所有相邻单元）图扩展之间选择，可接受值为 4 和 8。 |
| `<name>`.w_euc_cost | double | 1.0 | 应用于路径长度的权重。 |
| `<name>`.w_traversal_cost | double | 2.0 | 调节高代价节点被惩罚的严厉程度。由 g(neigh) 方程可知，代价感知项形成抛物线曲线；增大该值会使曲线更陡，从而在节点代价差异较大时（图变陡时 delta 增大）产生更强的区分度。 |
| `<name>`.use_final_approach_orientation | bool | false | 若为 true，规划器生成的路径最后一个位姿的朝向将设为接近朝向，即连接路径最后两点的向量方向。 |
| `<name>`.allow_unknown | bool | True | 是否允许在未知空间中规划。 |
| `<name>`.terminal_checking_interval | int | 5000 | 检查目标是否已取消或 planner 是否超时的迭代间隔次数。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

> **注意**
>
> 请阅读该仓库 README 链接中的说明，以便更好地理解如何调优此 planner。
>
> 要获得良好效果，还需要调优 costmap 的 `cost_scaling_factor` 参数。

## 示例（Example）

```
planner_server:
  ros__parameters:
    expected_planner_frequency: 20.0
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_theta_star_planner::ThetaStarPlanner" # In Iron and older versions, "/" was used instead of "::"
      how_many_corners: 8
      w_euc_cost: 1.0
      w_traversal_cost: 2.0

```
