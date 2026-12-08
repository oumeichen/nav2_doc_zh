# Tuning Guide（调参指南）

> 原文：[Tuning Guide](https://docs.nav2.org/tuning/index.html)

本指南旨在帮助用户调优导航系统。[Configuration Guide（配置指南）](../configuration-guide/index.md)列出了 Nav2 的全部参数，但对如何用其中最关键的参数调好一套系统着墨不多。本指南希望在 [First-Time Robot Setup Guide（首次机器人配置指南）](../setup-guides/index.md) 的首次搭建之外，提供进一步建议。这里不会覆盖所有参数（请务必查阅你所关心软件包的配置指南），但会给出若干有用的提示与技巧。

调参指南是持续更新的工作。若你发现缺少某些洞见，欢迎提交 issue 或 pull request，分享你的经验。本栏目由 Nav2 用户与维护者的贡献共同支撑，也欢迎你继续回馈社区。

## Inflation Potential Fields（膨胀势场）

维护者发现：许多用户与生态中的导航配置文件其实并未真正发挥 Inflation Layer（膨胀层）的作用。固然，你可以只在墙边膨胀一小圈半径，以惩罚危急碰撞；但膨胀层的真正价值，是在**整张地图**上形成一致的势场（potential field）。

一些最受欢迎的 ROS Navigation / Nav2 调参指南甚至[明确指出](https://arxiv.org/pdf/1706.09068.pdf)：在 inscribed costs 应用之后，在地图宽度方向形成平缓势场有显著收益——但实践中很少有人这么做。

这种习惯实际上会让 NavFn、Theta* 与 Smac Planner 产出的路径有些次优。它们更希望搜索平滑势场，而不是大片 0 代价空地，以便尽量走在空间中央，并更好地应对近处运动障碍。势场能在搜索算法撞上由膨胀引起的障碍物之前，就将搜索加权推向自由空间，让规划器尽可能给障碍物留出宽裕通道。

因此，维护者以及 ROS 中其他代价感知搜索规划器都建议：增大膨胀层的 cost scale 与半径，以在整张地图上产生平滑势场。对非常开阔的空地，中间保留 0 代价区域可以接受；但对走廊、货架通道等场景，请创建平滑势场以获得最佳性能。

## Robot Footprint vs Radius（机器人足迹 vs 半径）

Nav2 允许用两种方式描述机器人形状：几何 `footprint`，或包围机器人的圆的半径。在 ROS 1 中，通常合理的做法是始终指定半径近似——因为全局规划算法不用它，而局部规划器 / costmap 也内置了圆形假设。

但在 Nav2 中，已有多个规划与控制器算法会使用完整的 **SE2 footprint**。若机器人不是圆形，建议向规划器与控制器提供真实的几何足迹。这样它们才能规划或生成进入更紧凑空间的轨迹。例如，若机器人很长但很窄，圆形假设会不允许它进入仅比机身略宽的空间——因为按长度方向它“塞不进去”。

运动学可行规划器（如 Smac Hybrid-A*、Smac State Lattice）在提供真实足迹时，会用 SE2 footprint 做碰撞检测以生成运动学可行路径。截至 2021 年 12 月，所有控制器插件都支持完整足迹碰撞检测，以保证安全路径跟踪。若提供了足迹，它会被用于验证轨迹是否有效，建议你这么做。这能避免许多本可轻易避免的“卡住”情况。

若机器人确实是圆形，请继续使用 `robot_radius`。非圆形机器人仍用半径的三种合理理由：

- 机器人相对环境非常小（例如仓库中的遥控车）
- 算力极度有限，SE2 足迹检测会带来过重计算负担（例如嵌入式微处理器）
- 若计划使用全向规划器（如 Theta*、Smac 2D-A* 或 NavFn），可继续用圆形足迹——这些规划器本身不运动学可行，也不会真正利用 SE2 footprint

## Rotate in Place Behavior（原地旋转行为）

使用 [Rotation Shim Controller](../configuration-guide/packages/22_configuring-rotation-shim-controller.md) 时，机器人在开始跟踪全向路径之前会先原地旋转。这使开发者可以把控制器插件调优为专注路径跟踪，并开箱即用地获得干净的旋转。

加入该行为是因为部分现有控制器有怪癖：为某任务调参会使其变“僵硬”——或算法在处理全向路径时根本不会原地旋转（即便这是期望特性）。结果是：当机器人初始朝向与路径朝向差异很大时，出现笨拙、卡顿或甩尾。给控制器一个更好的跟踪起点，会显著降低调参难度，并对旁观者产生更直观的行为（至少一位维护者这样认为）。

注意：若使用非全向、运动学可行的规划器（如 Smac Hybrid-A*、Smac State Lattice），通常不需要这种行为优化。这类规划器会考虑机器人起始朝向生成路径，无需额外旋转行为。

该行为最适合：

- 能原地旋转的机器人，如差速与全向底盘
- 希望在开始跟踪与当前朝向显著不同的新路径时先原地旋转——或当为任务调参使急转困难时

## Planner Plugin Selection（规划器插件选型）

Nav2 开箱提供多种规划插件。首次配置请参阅 [Setting Up Navigation Plugins](../setup-guides/09_algorithm/01_select_algorithm.md) 了解算法风格的更详细说明，以及官方 [Navigation Plugins](https://docs.nav2.org/plugins/index.html) 获取当前可用插件完整列表（可能随时间更新）。

总体而言，下表是不同底盘类型下规划插件的较优选择指南：

| 插件名称 | 支持的机器人类型 |
|----------|------------------|
| NavFn Planner | 圆形差速、圆形全向 |
| Smac Planner 2D / Theta Star Planner | （圆形差速 / 全向等全向规划场景） |
| Smac Hybrid-A* Planner | 非圆或圆形阿克曼、非圆或圆形足式 |
| Smac Lattice Planner | 非圆差速、非圆全向、任意形状 |

若使用非圆机器人且算力很有限，可评估改用全向规划器（粒子假设类）的收益。维护者建议先从适合你平台的更先进算法起步，必要时再“降级”规划器。可行规划器的运行时间通常与全向规划器相当（有时更快），不要因它们较新而却步。

由于规划问题主要由机器人类型驱动，上表准确概括了维护者的建议。在圆形机器人范围内，规划算法选择取决于应用与期望行为：NavFn 通常产生宽幅扫掠曲线；Theta* 偏好直线且支持任意角度；Smac 2D 本质上是带代价感知惩罚的经典 A*。

> **注意**  
> 以上只是社区默认与可用的插件。针对特定应用 / 平台，你也可以一个都不用、自己编写——这正是 Nav2 框架的意图。详见 [Writing a New Planner Plugin](../plugin-tutorials/docs/06_writing_new_nav2planner_plugin.md)。若愿意把工作回馈社区，请提 ticket 或联系维护者！

## Controller Plugin Selection（控制器插件选型）

Nav2 开箱提供多种控制器插件。首次配置请参阅 [Setting Up Navigation Plugins](../setup-guides/09_algorithm/01_select_algorithm.md)，以及官方 [Navigation Plugins](https://docs.nav2.org/plugins/index.html)。

总体而言，下表是不同底盘类型与任务下控制器插件的一阶描述：

| 插件名称 | 支持的机器人类型 | 任务 |
|----------|------------------|------|
| DWB controller | 差速、全向 | 动态避障 |
| MPPI Controller | 差速、全向、阿克曼、足式 | 动态避障 |
| RPP controller | 差速、阿克曼、足式 | 精确路径跟踪 |
| Rotation Shim | 差速、全向 | 旋转到大致朝向 |
| VP controller | 差速、阿克曼、足式 | 高速路径跟踪 |

上述控制器在配置上均可处理圆形与任意形状机器人。

**Regulated Pure Pursuit（RPP）** 适合精确路径跟踪，通常与运动学可行规划器（如 State Lattice、Hybrid-A* 等）配对，因为这些路径在硬物理约束下已知可驾驭。不过它也可用于能轻松枢转到任意全向路径的差速机器人。若只想让机器人相当精确地跟路径，不做动态避障或偏离，这是首选插件。它简单几何，并会在近障与急转时减速。

**DWB** 与 **MPPI** 都会跟踪路径，但在有动态障碍时也会偏离路径以避障。DWB 通过对一组 critics 为多条轨迹打分实现。轨迹也可由可替换插件生成，开箱支持在有效速度与加速度限制内的 Omni 与 Diff。critics 可在运行时选择，权重可调，以塑造期望行为（如最小化路径距离、到目标距离或朝向等）。需要一定调参，但可以把 DWB 调成几乎任何单一任务都做得很好。

**MPPI** 则采用基于优化的方法：对先前最优轨迹加入随机扰动样本，以最大化一组基于插件的目标函数。就此而言它与 DWB 类似，但 MPPI 更现代、更先进，能更好应对环境中的动态主体，并因基于优化的轨迹规划产生更智能的行为，而非 DWB 的恒定动作模型。MPPI 计算成本中等偏高，但强烈推荐；因其能力已获得大量开发投入。通常开箱效果不错，但为特定行为可能需要重调部分参数。该包 README.md 含高效调参细节。

**Rotation Shim Plugin** 帮助 TEB、DWB 等插件在开始跟踪前先原地旋转到新路径朝向。这样你可以把局部轨迹规划器调到期望行为，而不必担心在很小欧氏距离内完成大角度转向。有些为精确跟踪重度调参的控制器动作受限，不能干净地转到新朝向；另一些因采样需要一定平动速度而出现“螺旋甩出”、无法原地旋转。该插件有助于缓解问题，使原地旋转更平滑。

最后，**Vector Pursuit（VP）** 也是不错的路径跟踪方案，与 RPP 一样常搭配运动学可行规划器。它比 RPP 更进一步，会考虑路径朝向。VP 能以高速处理复杂路径，但仍是简单几何控制器，算力需求低。

> **注意**  
> 以上只是社区默认与可用插件。针对特定平台 / 公司，你也可以自己编写。详见 [Writing a New Controller Plugin](../plugin-tutorials/docs/03_writing_new_nav2controller_plugin.md)。欢迎贡献回社区！

## Caching Obstacle Heuristic in Smac Planners（Smac 规划器中缓存障碍启发式）

Smac 的 Hybrid-A* 与 State Lattice 规划器提供选项 `cache_obstacle_heuristic`。可用于在重规划到同一目标位姿之间缓存启发式，从而显著提升规划速度（视多种因素约为 40%–300%）。障碍启发式用于把机器人导向空间中央、尊重代价，并驱动运动学可行搜索沿走廊走向有效解。可把它想成一次 2D 代价感知搜索，在需要更费力的完全可行搜索 / SE2 碰撞检测之前，先“预热”规划器该往哪走。

这对提升重规划性能很有用。但若缓存该启发式，它不会随 costmap 的最新信息更新以引导搜索。规划时，规划器仍会用最新代价信息做碰撞检测，因此**不会影响路径安全性**。不过它可能把搜索导向新近被堵的走廊，或引向有新动态障碍的区域——若整块解空间被堵住，反而会显著变慢。

因此维护者建议：仅在大体静态环境（移动物不多、变化不大、全局 costmap 不使用实时传感器更新等）中、跨大空间规划到单一目标时启用。Nav2 目标切换之间该启发式会用最新信息更新，因此若目标切换非常频繁，帮助不大。

## Costmap2D Plugins（Costmap2D 插件）

Costmap2D 有多种可用插件（也可自己编写！）：

- `StaticLayer`：用于设置来自 SLAM 的地图（预建或正在实时构建），以确定环境尺寸，并设置墙、房间等供全局规划的关键特征
- `InflationLayer`：以指数函数膨胀 lethal costs，帮助导航算法远离墙壁并快速检测碰撞
- `ObstacleLayer`：用于 2D 平面激光，或算力不足无法对 3D 传感器使用 3D 层时的 2D costmap 层。若算力足够，对 3D 数据请用更准确的 `VoxelLayer`
- `VoxelLayer`：用于非平面 2D 激光或基于射线清除的深度相机的 3D costmap 层。因数据稀疏，不适合 3D 激光
- `SpatioTemporalVoxelLayer`：用于 3D 激光、非平面 2D 激光或基于时间衰减的深度相机处理。适合传感器覆盖广（如 3D 激光或多深度相机）的机器人，因不做射线投射而降低计算开销
- `RangeLayer`：将声呐、IR 或其他测距传感器纳入 costmap
- `DenoiseLayer`：从最终 costmap 去除椒盐噪声以过滤未滤除噪声；也可去除可配置大小的簇，以在没有时间衰减时减轻动态障碍影响
- `PluginContainerLayer`：组合本插件内指定的 costmap 层，得到这些层乘积的内部 costmap。可在同一父 costmap 内隔离不同层组合，例如对 static 与 obstacle 层应用不同膨胀层

另外还有 costmap filters：

- `KeepoutFilter`：在 costmap 中标记禁行区、更高权或更低权区域
- `SpeedFilter`：按位置降低或提高机器人速度
- `BinaryFilter`：在特定区域启用或禁用某个二进制话题

注意：costmap filters 可与 `VectorObject` 服务器配对，用矢量化区域替代栅格地图区域，共享同一套软件。

## Symmetric Yaw Tolerance（对称偏航容差）

对前进与后退能力相当的机器人，可设置 `symmetric_yaw_tolerance: true`，使机器人到达目标时不必做不必要的 180° 旋转。对对称机器人（例如两端都有传感器的差速车）尤其有用——此时你不关心控制器最终停在哪个朝向。

若希望控制对称机器人最终朝向，请参阅 ROSCon 2023 的 [Bidirectional navigation with Nav2](https://vimeo.com/879000809)，了解如何用 Nav2 配置与调优双向导航。它说明了如何调控制器、规划器及其他设置，以实现没有传统“车头”的平台上的无偏置导航。

- `SimpleGoalChecker`：若机器人在目标朝向或目标朝向 +180° 的容差内，即接受到达目标
- `GoalAngleCritic (MPPI Controller)`：按到目标朝向或翻转朝向的最小角距离为轨迹打分

## Nav2 Launch Options（Nav2 Launch 选项）

Nav2 的 launch 文件设计得非常可配置。对任何严肃应用，用户应以 `nav2_bringup` 作为导航 launch 系统的基础，但应迁移到自己仓库中的特定工程。常见做法是建一个 `<robot_name>_nav` 配置包，存放 launch 与参数文件。

在 `nav2_bringup` 中，主入口文件是 `tb3_simulation_launch.py`。这是仿真机器人的主文件，包含以下配置：

- `slam`：是否用 AMCL 或 SLAM Toolbox 做定位和/或建图。默认 `false`（使用 AMCL）
- `map`：导航用地图文件路径。默认包内 `maps/` 目录的 `map.yaml`
- `world`：仿真世界文件路径。默认包内 `worlds/` 目录
- `params_file`：主导航配置文件。默认包内 `params/` 目录的 `nav2_params.yaml`
- `autostart`：是否自动启动生命周期管理系统。默认 `true`，创建后将 Nav2 栈转换到 activated 状态以备使用
- `use_composition`：各 Nav2 服务器是否以独立进程启动，或放入单一 composition 节点以节省 CPU/内存。默认 `true`（单进程 Nav2）
- `use_intra_process_comms`：节点间是否使用 ROS 2 进程内通信。默认 `false`
- `use_respawn`：崩溃的服务器是否自动重启。若同时配置了 lifecycle manager，系统已激活后因崩溃退出时，manager 会尝试把系统再转换起来。仅在非 composition bringup 下有效（否则节点都在同一进程/容器中）
- `use_sim_time`：是否让所有节点使用仿真时间。默认仿真为 `true`
- `rviz_config_file`：rviz 配置文件路径。默认 `rviz/` 目录中的文件
- `use_simulator`：是否随 Nav2 启动 Gazebo。默认 `true`
- `use_robot_state_pub`：是否启动 robot state publisher 将 URDF 变换发布到 TF2。默认 `true`
- `use_rviz`：是否启动 rviz。默认 `true`
- `headless`：是否只启动后台 Gazebo、不启动前端窗口。默认 `true`（显示 Gazebo 窗口——原文如此；实际语义以当前 bringup 默认为准）
- `namespace`：启动机器人所用命名空间
- `robot_name`：要启动的机器人名称
- `robot_sdf`：包含 Gazebo 插件与仿真设置的机器人 gazebo 配置文件路径
- `x_pose`、`y_pose`、`z_pose`、`roll`、`pitch`、`yaw`：设置仿真中机器人初始位姿的参数

## Performance in ROS 2: RMW, Node Composition, Intra-process Communication, and QoS

在 Nav2 中，强烈建议将 `use_composition` 设为 `true`，以启用节点组合、降低进程开销并普遍提升系统效率。但是否启用进程内通信、以及选用哪种 RMW，取决于具体应用。

下表汇总了不同 RMW 与进程内通信（IPC）设置下的 CPU 占用，测量来自 TurtleBot4 仿真（`ros2 launch nav2_bringup tb4_simulation_launch.py`）。基线对应测试时最新 Rolling 提交（2025 年 12 月）。

| 中间件 | 配置 | CPU 占用 (%) |
|--------|------|--------------|
| Zenoh | Baseline | 4.5% |
| Zenoh | IPC enabled (SharedPtr) | 6.0% |
| Zenoh | IPC + ConstSharedPtr | 5.8% |
| CycloneDDS | Baseline | 18.3% |
| CycloneDDS | IPC enabled (SharedPtr) | 17.8% |
| CycloneDDS | IPC + ConstSharedPtr | 16.1% |
| FastDDS | Baseline | 6.8% |
| FastDDS | IPC enabled (SharedPtr) | 7.8% |
| FastDDS | IPC + ConstSharedPtr | 7.8% |

如表所示，启用进程内通信会提高 FastDDS 与 Zenoh 的 CPU 占用，而 CycloneDDS 的 CPU 占用会下降。

更多细节见：[Discourse 讨论帖](https://discourse.openrobotics.org/t/performance-characteristics-subscription-callback-signatures-rmw-implementation-intra-process-communication-ipc/)

关于 QoS，我们提供 `allow_parameter_qos_overrides` 参数，可按需自定义 QoS。

若有更多发现，欢迎开 PR 分享，我们很乐意收录！

## Other Pages We’d Love To Offer（我们还希望补充的页面）

若你愿意帮忙，一些想法见 [docs.nav2.org issue #204](https://github.com/ros-navigation/docs.nav2.org/issues/204)；任何你认为有洞见的内容我们都欢迎！

---

返回 [仓库首页](../../README.md)
