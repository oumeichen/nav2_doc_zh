# Roadmaps（路线图）

> 原文：[roadmap/roadmap.html](https://docs.nav2.org/roadmap/roadmap.html)

下列条目是 Nav2 维护者对各 ROS 2 发行版承诺完成的主要问题与功能。  
这**不是**计划功能或新发行版变更的完整清单，仅表示对 [ROS 2 Roadmap](https://docs.ros.org/en/rolling/Roadmap.html) 中 REP-2005 相关仓库的直接承诺，便于了解投入重点。

已完成的重要变更完整列表见 [Migration Guides（迁移指南）](../migration-guides/index.md)。

## Lyrical Roadmap

| 功能 | 规模 / 状态 |
| --- | --- |
| Controller Server 与插件重构：集中路径处理，以及横向误差（crosstrack error）估计与约束 | Large (In Progress) |
| 将 `rclcpp` 类型大规模重构为 `nav2` 类型，以实现 ROS API 抽象 | Large (in progress) |
| 改进所有控制与行为插件接近目标时的动态可行性 | Medium (DONE) |
| 引入 Vector Object Server，用多边形增强 Costmap Filters（而非仅标注掩码） | Medium (DONE) |
| [Continued Route Server](https://github.com/ros-navigation/navigation2/issues/5082) | Medium |
| 为 Nav2 行为树任务增加 Pause / Resume | Medium (DONE) |
| 所有点云订阅使用 PointCloud Transport | Medium (DONE) |
| 更新并精炼行为树，使行为更智能 | Medium |
| 修复 Smac Planner 中 statics，使同一 server 内多实例互不冲突 | Medium (DONE) |
| 创建环境建模、传感器处理与外部模型集成框架的初始原型 | Large |

## Kilted Roadmap

| 功能 | 规模 / 状态 |
| --- | --- |
| 发布 Route server | Large (DONE) |
| 允许 Smac 规划器目标不指定朝向 | Medium (DONE) |
| 允许 docking server 正向与反向对接 | Medium (DONE) |

## Jazzy Roadmap

| 功能 | 规模 / 状态 |
| --- | --- |
| [Smac Planner Improvements](https://github.com/ros-navigation/navigation2/issues/3172) | Large (DONE) |
| Get CI Green Again | Small (DONE) |
| 多项 MPPI 改进 | Medium (DONE) |
| [Fuse Migration](https://github.com/ros-navigation/navigation2/issues/2598) | Medium (incomplete) |
| [Ignition Migration](https://github.com/ros-navigation/navigation2/issues/2997) | Medium (DONE) |
| [Route Graph Planner](https://github.com/ros-navigation/navigation2/issues/2229) | Large (in progress) |
| 提供高级能力教程（如 GPS、VIO） | Medium (DONE) |
| 全栈尊重 ROS Time | Medium (DONE) |
| TwistStamped Migration | Medium (DONE) |
| Collision Monitor 按速度调度的多边形 | Medium (DONE) |
| Nav2 自动对接能力 | Medium (DONE) |

## Iron Roadmap

| 功能 | 规模 / 状态 |
| --- | --- |
| [Pluginize Navigators](https://github.com/ros-navigation/navigation2/issues/3335) | Medium (DONE) |
| [MPPI Controller](https://github.com/ros-navigation/navigation2/pull/3350) | Very Large (DONE) |
| [Route Graph Planner](https://github.com/ros-navigation/navigation2/issues/2229) | Large (incomplete) |
| 单元测试覆盖率 90% | Small (DONE) |
| [Velocity Smoother](https://github.com/ros-navigation/navigation2/pull/2964) | Medium (DONE) |
| 全栈尊重 ROS Time | Medium (incomplete) |

## Humble Roadmap

| 功能 | 规模 / 状态 |
| --- | --- |
| [Nav2 1 Node Per Server](https://github.com/ros-navigation/navigation2/issues/816) | Medium (DONE) |
| [Smac Lattice Planner](https://github.com/ros-navigation/navigation2/issues/1710) | Large (DONE) |
| [Safety Collision Nodes](https://github.com/ros-navigation/navigation2/issues/1899) | Medium (DONE) |
| [Fix Min Range Bug](https://github.com/ros-navigation/navigation2/pull/2460) | Small (DONE) |
| [Move Development from Master to Rolling](https://github.com/ros-navigation/navigation2/issues/2337) | Small (DONE) |
| 测试覆盖率提升至 88% | Medium (DONE) |
| [Complete First Time Guide](https://github.com/ros-navigation/navigation2/issues/1589) | Medium (DONE) |
| [Rotation Shim Controller](https://github.com/ros-navigation/navigation2/pull/2718) | Small (DONE) |
| [Dynamic Composition](https://github.com/ros-navigation/navigation2/issues/2147) | Medium (DONE) |
