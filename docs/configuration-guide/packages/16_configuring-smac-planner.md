# 配置 Smac Planner（Configuring Smac Planner）

> 原文：[Smac Planner](https://docs.nav2.org/configuration/packages/configuring-smac-planner.html)  
> 所属：[Configuration Guide](../index.md)

源码、`README` 以及设计说明与性能指标见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_smac_planner)。下文有简要说明，但 `README` 包含该框架与各 planner 实现的最详细概述。

Smac Planner 插件实现了三种基于 A* 的规划算法：2D A*、Hybrid-A* 和 State Lattice 路径规划器。值得注意的是，2021 年 6 月与 2021 年 12 月，该包进行了多次重大更新，路径质量与运行时间均提升约 2–3 倍。

## 提供的插件（Provided Plugins）

以下插件位于 `nav2_smac_planner` 包中。各插件的详细配置见对应页面。

- [Smac 2D Planner](https://docs.nav2.org/configuration/packages/smac/configuring-smac-2d.html)
- [Smac Hybrid-A* Planner](https://docs.nav2.org/configuration/packages/smac/configuring-smac-hybrid.html)
- [Smac State Lattice Planner](https://docs.nav2.org/configuration/packages/smac/configuring-smac-lattice.html)

## 说明（Description）

`nav2_smac_planner` 包包含优化的模板化 A* 搜索算法，用于为多种机器人类型创建多种基于 A* 的规划器。它使用模板节点类型来开发不同的基于搜索的规划器。

我们使用 `SmacPlanner2D` 规划器（实现 cost-aware A* 规划器）支持圆形差速驱动与全向驱动机器人。我们使用 `SmacPlannerHybrid` 插件（实现 Hybrid-A* 规划器）支持类车（Ackermann）与腿式车辆。我们使用 `SmacPlannerLattice` 插件（实现 State Lattice 规划器）支持非圆形、任意形状及任意模型的车辆（例如 omni、diff、ackermann、legged、custom）。它包含 ackermann、legged、差速驱动与全向车辆的控制集与生成器，但你也可以为其他机器人类型或不同规划行为提供自定义控制集。

后两种插件均满足运动学约束并支持倒车。通过高度优化的启发式函数与高效编程，其性能与 2D-A*、NavFn 等 2D 对应算法相近。下方示例展示了三种 planner 规划约 75 m 路径的情况：

- Hybrid-A* 在 144 ms 内完成路径计算
- State Lattice 在 113 ms 内完成路径计算
- 2D A* 在 243 ms 内完成路径计算

作为参考：NavFn 在 146 ms 内完成路径计算，且存在较明显的路径不连续伪影。

典型规划时间在某些环境下低于 100 ms，偶尔接近 200 ms。三种 planner 的性能与 ROS Navigation 生态中长期使用的朴素 2D 搜索算法大致相当，同时实现了运动学可行性、倒车支持，并采用现代前沿技术。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/planners_plugins/smac/assets/3planners.png" alt="3planners.png" width="800">

</p>

图 8：2D A*（面板 1）、Hybrid-A*（面板 2）、State Lattice（面板 3）
