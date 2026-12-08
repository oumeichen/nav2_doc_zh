# 配置 Navigation Plugin

> 原文：[Setting Up Navigation Plugins](https://docs.nav2.org/setup_guides/algorithm/select_algorithm.html)  
> 所属：[Setup Guides](../index.md)

本指南部分说明机器人如何利用不同的 planner 与 controller algorithm 完成 navigation 任务。我们将介绍可根据机器人类型与环境选用的 algorithm plugin。

## Planner 与 Controller Server

Nav2 中的 navigation algorithm 通过运行在 ROS action server 上的 plugin 实现——包括 planner server、controller server 与 behavior server（及其他）。本节讨论 planner server 与 controller server，它们是 navigation stack 的核心。每个 server 可实现一个或多个 algorithm plugin，各自针对特定 action 或机器人状态配置。本指南将根据机器人类型与部署环境介绍不同 algorithm；behaviors、smoothers 等取决于具体应用而非硬件/环境，故不在此给出泛化建议。

planner server 负责实现计算机器人路径的 algorithm。例如，一个 plugin 可配置为计算两个较近位置之间的简单最短路径，另一个 plugin 则计算覆盖整个机器人环境的路径。

controller server 生成机器人在局部环境中完成任务所需的控制量。这些任务包括但不限于：跟随 planner server 生成的路径、沿路径避开动态障碍物，乃至对接 docking station 充电。

如前所述，planner server 与 controller server 维护一个或多个 plugin 的映射，针对特定环境、场景或任务选用相应 plugin。例如，controller server 可有一个 plugin 在长 corridor 中沿路径居中行驶，另一个 plugin 在 crowded 场所避开动态障碍物。根据机器人任务选择 planning algorithm，可通过 navigation system 或 application server 的 behavior tree 完成。

> **参见**  
> 关于 Navigation Server 的深入讨论，请参阅 Navigation Concepts 类别下的 [Navigation Servers](https://docs.nav2.org/concepts/index.html#navigation-servers) 一节。

## 选择 Algorithm Plugin

本节介绍 planner server 与 controller server 的部分可用 algorithm plugin，说明各 algorithm 的用途及推荐适用的机器人类型，并展示为各 server 指定 plugin 的 yaml 配置示例。

> **注意**  
> 可用 algorithm plugin 不限于本节所列。你也可以创建自定义 plugin，Nav2 也会定期添加新 plugin。编写自定义 plugin 的教程见 [Writing a New Planner Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_nav2planner_plugin.html) 与 [Writing a New Controller Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_nav2controller_plugin.html)。所有可用 Nav2 plugin 及说明见 [Navigation Plugins Section](https://docs.nav2.org/plugins/index.html)。

### Planner Server

planner server 的 algorithm plugin 利用传感器捕获的环境表示寻找机器人路径。部分 algorithm 在环境 grid space 中搜索，另一些则在扩展机器人可能状态的同时考虑路径可行性。

如前所述，planner server 可使用在 grid space 上工作的 plugin，例如 `NavFn Planner`、`Smac Planner 2D` 和 `Theta Star Planner`。[NavFn planner](https://docs.nav2.org/configuration/packages/configuring-navfn.html) 是使用 Dijkstra 或 A* 的 navigation function planner。[Smac 2D planner](https://docs.nav2.org/configuration/packages/configuring-smac-planner.html) 在 4 或 8 连通邻域上实现 2D A* algorithm，并带 smoother 与 multi-resolution query。[Theta Star planner](https://docs.nav2.org/configuration/packages/configuring-thetastar.html) 是 Theta* 的实现，通过 line of sight 创建非离散 oriented 的路径段。

使用 grid space algorithm 时可能遇到的问题是：无法保证为任意类型机器人生成可行驶路径。例如，`NavFn Planner` 使用机器人圆形 footprint（通过最大截面半径近似）并按 costmap grid cell 检测碰撞，不保证能为非圆形机器人在 tight space 中规划可行路径。此外，这些 algorithm 也不适合有 turning constraint 的 ackermann 与 legged 机器人。因此，这些 plugin 最适合可任意方向行驶或能安全原地旋转的机器人，如圆形 differential 与圆形 omnidirectional 机器人。

另一 planner plugin 是 [Smac Hybrid-A* planner](https://docs.nav2.org/configuration/packages/configuring-smac-planner.html)，支持任意形状的 ackermann 与 legged 机器人。它是高度优化、完全可重配置的 Hybrid-A* 实现，支持 Dubin 与 Reeds-Shepp motion model。该 algorithm 在扩展候选路径时考虑机器人最小 turning radius constraint，并使用完整 footprint 进行 collision avoidance，因此适合需要完整 footprint collision checking 的任意形状机器人，也可用于高速机器人——须谨慎导航以避免翻车、打滑或在高速下倾倒负载。

还有基于 State Lattice planner 的 `Smac Lattice planner` plugin。它在扩展机器人 state space 的同时确保路径符合 kinematic constraint，并提供 minimum control set，以 minimal reconfiguration 支持任意形状与尺寸的 differential、omnidirectional 与 ackermann 车辆。

#### 小结

| Plugin 名称 | 支持的机器人类型 |
| --- | --- |
| NavFn Planner | Circular Differential, Circular Omnidirectional |
| Smac Planner 2D | Circular Differential, Circular Omnidirectional |
| Theta Star Planner | Circular Differential, Circular Omnidirectional |
| Smac Hybrid-A* Planner | Non-circular or Circular Ackermann, Non-circular or Circular Legged |
| Smac Lattice Planner | Non-circular Differential, Non-circular Omnidirectional |

#### 示例配置

```
planner_server:
  ros__parameters:
    planner_plugins: ['GridBased']
    GridBased:
      plugin: 'nav2_navfn_planner::NavfnPlanner' # In Iron and older versions, "/" was used instead of "::"

```

上方为 planner server 的示例配置。`planner_plugins` 参数接受映射的 planner plugin 名称列表。对于 `planner_plugins` 中定义的每个 plugin namespace（示例中为 `GridBased`），在 `plugin` 参数中指定要加载的 plugin 类型。还须在该 namespace 中按所用 algorithm 指定额外配置。详见 [Configuration Guide](https://docs.nav2.org/configuration/index.html)。

### Controller Server

默认 controller plugin 是 [DWB controller](https://docs.nav2.org/configuration/packages/configuring-dwb-controller.html)。它实现改进的 Dynamic Window Approach（DWA）algorithm，配合可配置 plugin 计算机器人控制命令。该 controller 使用 `Trajectory Generator plugin` 生成可能轨迹集合，再由一个或多个 `Critic plugin` 评估，每个 critic 按配置给出不同分数；各 `Critic plugin` 分数之和决定轨迹总分，得分最高的轨迹决定输出 command velocity。

`DWB controller` 可用于圆形或非圆形 differential 机器人，以及圆形或非圆形 omnidirectional 机器人。若配备能生成考虑机器人最小 curvature constraint 的可能轨迹集的 `Trajectory Generation plugin`，也可配置用于 ackermann 与 legged 机器人。

controller server 的另一示例 plugin 是 [TEB controller](https://github.com/rst-tu-dortmund/teb_local_planner)，一种 MPC time optimal controller。它实现 Timed Elastic Band（TEB）方法，根据执行时间、与障碍物的距离及 kinematic constraint 下的可行性优化机器人轨迹，可用于 differential、omnidirectional、ackermann 与 legged 机器人。

本节另一示例是 [Regulated Pure Pursuit controller（RPP）](https://docs.nav2.org/configuration/packages/configuring-regulated-pp.html)。它在 pure pursuit algorithm 基础上增加 regulation heuristic function，以管理 collision 与 velocity constraint，面向 service 或 industrial 机器人需求，适用于 differential、ackermann 与 legged 机器人。

最后一个示例是 [Vector Pursuit Controller](https://github.com/blackcoffeerobotics/vector_pursuit_controller)。它实现 [Vector Pursuit algorithm](https://apps.dtic.mil/sti/pdfs/ADA468928.pdf)，使用 screw theory 计算 command velocity，适合高速 path tracking、急转弯或计算资源受限的场景，可用于 differential、ackermann 与 legged 机器人。

#### 小结

| Plugin 名称 | 支持的机器人类型 | 适用任务 |
| --- | --- | --- |
| DWB controller | Differential, Omnidirectional | Dynamic obstacle avoidance |
| TEB Controller | Differential, Omnidirectional, Ackermann, Legged | Time-optimal trajectory |
| RPP controller | Differential, Ackermann, Legged | Exact path following |
| MPPI controller | Differential, Ackermann, Legged, Omnidirectional | Modern MPC controller |
| VP controller | Differential, Ackermann, Legged | High speed path tracking |

上述 algorithm 均适用于圆形与非圆形机器人。

#### 示例配置

```
controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath"]
    FollowPath:
       plugin: "dwb_core::DWBLocalPlanner"

```

上方为 controller server 的基础示例配置。`controller_plugins` 参数定义 controller plugin 的映射名称列表。与 planner server 类似，`controller_plugins` 中每个 namespace（示例中为 `FollowPath`）必须在 `plugin` 参数中定义所用 plugin 类型，并在该 namespace 中为所选 algorithm 进行额外配置。详见 [Configuration Guide](https://docs.nav2.org/configuration/index.html)。

> **注意**  
> planner server、controller server 及 Nav2 其他 server 在 ROS 2 中通过 lifecycle node 启动。lifecycle node 便于 server 的 bringup 与 teardown。lifecycle node 管理将在下一教程中讨论。

## 小结

本教程讨论了 Nav2 planner server 与 controller server 的角色与配置。概括而言，这些 server 托管一个或多个 algorithm plugin 的映射，根据机器人结构与周围环境选用。我们还描述了几个 planner 与 controller server 的可用 plugin，帮助你判断哪些 plugin 适合你的机器人，并提供了简单的实例化配置示例。所选 algorithm plugin 的详细配置参数请参阅其 configuration guide。
