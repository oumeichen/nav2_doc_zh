# Dashing to Eloquent（从 Dashing 到 Eloquent）

> 原文：[migration/Dashing.html](https://docs.nav2.org/migration/Dashing.html)

从 ROS 2 Dashing 迁移到 Eloquent 时，Nav2 还引入了许多稳定性改进，此处不再逐一展开。

## New Packages（新软件包）

Navigation2 新增软件包 `nav2_waypoint_follower`。
waypoint follower 是一个 action server：接收待依次经过的 waypoint 列表并按顺序跟踪。
参数 `stop_on_failure` 决定：单个 waypoint 失败时，机器人是继续前往下一个 waypoint，还是向 action client 返回失败。
waypoint follower 也是如何使用 Navigation2 action server 完成基础自主任务的参考应用。

Navigation2 新增用于控制与 SLAM 的算法。
Timed-Elastic Band（TEB）控制器已实现，[源码见此处](https://github.com/rst-tu-dortmund/teb_local_planner)。
它是独立的 controller 插件，可替代 DWB controller。
Nav2 还将 SLAM Toolbox 作为 ROS 2 的默认 SLAM 实现，取代 Cartographer。

## New Plugins（新插件）

Eloquent 在导航栈中重新引入 pluginlib 插件。`nav2_core` 定义用于实现 controller、planner、recovery 与 goal checker 插件的插件头接口。
所有算法（NavFn、DWB、recoveries）都作为插件接口加入，并创建了对应的服务器通用软件包。`nav2_planner` 是承载 planner 插件的规划 action server。`nav2_controller` 是承载 controller 插件的控制 action server。`nav2_recovery` 是承载 recovery 插件的恢复 action server。

新增 recovery 插件包括 backup：在无碰撞时按给定距离后退。
此外新增 wait recovery：在再次尝试导航前等待可配置时长。
该插件对时间相关障碍，或暂停导航以等待场景变得不那么动态，尤其有用。

新增许多 behavior tree 节点。这些节点在 behavior tree 引擎中硬编码。
Behavior tree cpp v3 支持插件，将在下一发行版中完成转换。

## Navigation2 Architectural Changes（Navigation2 架构变更）

`nav2_world_model` 软件包被移除。`nav2_planner` 与 `nav2_controller` 服务器现在各自托管相关 costmap。
此举用于减少网络流量，并确保系统安全关键元素使用最新信息。
如上所述，插件被引入栈中，这些服务器各自托管导航、控制与 costmap layer 插件。

Map server 大幅重构，但外部 API 保持不变。它现在使用 SDL 库加载图像。

栈内各处 pose 估计现均基于 TF。
此前，导航栈部分组件只从 `/amcl_pose` topic 以不规则频率更新位姿。
这显然精度低、延迟高。
所有定位现均基于从 global frame 到 robot frame 的 TF 树。

Eloquent 之前，ROS 2 尚无可用的 action server 与 client。
Navigation2 此前使用称为 Tasks 的接口。
Eloquent 现包含 actions，并创建简单的 action server 接口，现已在整个栈中使用。
Tasks 已被移除。

---

[← 迁移指南目录](index.md) | [Eloquent → Foxy →](02_eloquent.md)
