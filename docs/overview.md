# Nav2

> 原文：[Nav2 — Nav2 1.0.0 documentation](https://docs.nav2.org/index.html)  
> 本文为官方文档首页的中文参考译文，并保留原文配图。

<p align="center">
  

<img src="https://docs.nav2.org/rolling/assets/nav2_logo_powered.png" alt="nav2_logo_powered.png" width="800">

</p>

## 赞助方（Our Sponsors）

<p align="center">
  

<img src="https://docs.nav2.org/rolling/assets/sponsors/sponsors_oct_2026.png" alt="sponsors_oct_2026.png" width="800">

</p>

## 服务（Services）

如需与 Nav2 相关的专业服务，请联系 Open Navigation：info@opennav.org。

## 概述（Overview）

Nav2 是 ROS Navigation Stack 的专业支持继任者，将驱动自动驾驶汽车的同类技术下沉、优化并重做，面向移动机器人与水面机器人。该项目使移动机器人能够在复杂环境中导航，完成用户定义的应用任务，并几乎适配任意一类机器人运动学。它不仅能从 A 点移动到 B 点，还可设置中间位姿，并表达物体跟随、全覆盖导航等其他类型任务。Nav2 是生产级、高质量的导航框架，已获全球 100+ 家公司信任。

它提供感知、规划、控制、定位、可视化等能力，用于构建高可靠的自主系统：可从传感器与语义数据计算环境模型，动态规划路径，计算电机速度，避障，并组织更高层的机器人行为。若想了解本项目的相关项目、使用机器人、与 ROS1 对比、维护者等信息，请参阅 [About and Contact](https://docs.nav2.org/about/index.html)。若想了解导航与 ROS 相关概念，请参阅 [Navigation Concepts](https://docs.nav2.org/concepts/index.html)。

Nav2 通过行为树（Behavior Trees）编排多个独立的模块化服务器，以创建可定制、智能化的导航行为。任务服务器可用于计算路径、控制量、恢复行为，或任何其他与导航相关的任务。这些独立服务器通过 ROS 接口（如 Action Server 或 Service）与行为树（BT）通信。一台机器人可使用多棵不同的行为树，以完成多种独特而复杂的任务。

下图可帮助你初步了解 Nav2 的结构。注意：在各自的服务器中，可以为控制器（Controller）、规划器（Planner）和恢复行为（Recovery）配置多个插件，从而形成上下文相关的导航行为。各服务器也会向 BT Navigator 返回状态指示，以便根据结果执行上下文相关行为。

<p align="center">
  

<img src="https://docs.nav2.org/rolling/assets/nav2_architecture.png" alt="nav2_architecture.png" width="800">

</p>

Nav2 的预期输入包括：符合 [REP-105](https://www.ros.org/reps/rep-0105.html) 的 TF 变换、（若使用 Static Costmap Layer）地图源、BT XML 文件，以及相关传感器数据。在正确配置后，它将为全向或非全向机器人的电机提供有效速度指令。目前支持所有主要机器人类型：全向（holonomic）、差速（differential-drive）、足式（legged）以及阿克曼/类车（ackermann）底盘！并分别支持圆形与任意形状机器人，以进行 SE2 碰撞检测。

它提供的工具包括：

- 加载、提供与存储地图
- 在给定地图上定位机器人（由 SLAM 提供初始地图）
- 在环境中规划完整路径，甚至可为大型机器人做运动学可行规划
- 控制机器人跟踪路径，并动态调整以避免碰撞
- 平滑路径，使其更连续、平滑和/或可行
- 将传感器数据转换为世界环境模型
- 使用行为树构建复杂且高度可定制的机器人行为
- 在失败、人工干预或其他情况下执行预定义行为
- 跟随由航点组成的顺序任务（mission）
- 管理系统程序生命周期，并为各服务器提供看门狗
- 易于动态加载的插件，用于自定义算法、行为等
- 监控原始传感器数据，以应对即将发生的碰撞或危险情况
- 以 Python 风格与 Nav2 及其内部任务服务器交互的 Python3 API
- 对输出速度进行平滑，以保证指令的动态可行性
- ……以及更多！

我们还提供一组起步用插件。全部插件列表见 [Navigation Plugins](https://docs.nav2.org/plugins/index.html)——它们覆盖常见行为与机器人平台类型的广泛算法。

## 发行版（Distributions）

Nav2 可在多个 ROS 2 发行版中使用，支持级别有所不同：

<div class="distro-grid">
<div class="distro-card">
<div class="name">Rolling Ridley</div>
<div class="status">开发中（Development）</div>
<img src="https://docs.nav2.org/rolling/assets/distro_graphics/rolling.png" alt="rolling.png" style="max-width:100%;height:auto">
</div>
<div class="distro-card">
<div class="name">Kilted Kaiju</div>
<div class="status">积极支持（Active Support）</div>
<img src="https://docs.nav2.org/rolling/assets/distro_graphics/kilted.png" alt="kilted.png" style="max-width:100%;height:auto">
</div>
<div class="distro-card">
<div class="name">Jazzy Jalisco</div>
<div class="status">积极支持（Active Support）</div>
<img src="https://docs.nav2.org/rolling/assets/distro_graphics/jazzy.png" alt="jazzy.png" style="max-width:100%;height:auto">
</div>
<div class="distro-card">
<div class="name">Iron Irwini</div>
<div class="status">已终止支持（End of Life）</div>
<img src="https://docs.nav2.org/rolling/assets/distro_graphics/iron.png" alt="iron.png" style="max-width:100%;height:auto">
</div>
<div class="distro-card">
<div class="name">Humble Hawksbill</div>
<div class="status">维护中（Maintained）</div>
<img src="https://docs.nav2.org/rolling/assets/distro_graphics/humble.png" alt="humble.png" style="max-width:100%;height:auto">
</div>
<div class="distro-card">
<div class="name">Galactic Geochelone</div>
<div class="status">已终止支持（End of Life）</div>
<img src="https://docs.nav2.org/rolling/assets/distro_graphics/galactic.png" alt="galactic.png" style="max-width:100%;height:auto">
</div>
</div>

## 相关项目（Related Projects）

欢迎了解与 Nav2 相关的项目：

- [BehaviorTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP)
- [Robot Localization](https://docs.ros.org/en/rolling/p/robot_localization/)
- [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox)
- [Fuse](https://github.com/locusrobotics/fuse)

---

下一步可阅读：[Getting Started — 安装](getting-started/01_installation.md)
