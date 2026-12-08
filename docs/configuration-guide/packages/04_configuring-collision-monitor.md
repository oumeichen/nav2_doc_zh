# 配置 Collision Monitor（Configuring Collision Monitor）

> 原文：[Configuring Collision Monitor](https://docs.nav2.org/configuration/packages/configuring-collision-monitor.html)  
> 所属：[Configuration Guide](../index.md)

源码、`README`（含设计说明与指标）见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_collision_monitor)。

`nav2_collision_monitor` 包包含提供额外机器人安全层的节点，即 Collision Monitor 与 Collision Detector。Collision Monitor 是在紧急停止级别监控并防止潜在碰撞的节点，它使用传感器输入数据，绕过 costmap 与轨迹规划器，执行若干与碰撞避免相关的任务。Collision Detector 的工作方式与 Collision Monitor 类似，但不影响机器人速度；它仅通过话题消息通知已配置的源在已配置的多边形内检测到数据。

## 提供的节点（Provided Nodes）

以下节点位于 `nav2_collision_monitor` 包内。请参阅各页面了解单独的配置信息。

- [Collision Monitor Node](https://docs.nav2.org/configuration/packages/collision_monitor/configuring-collision-monitor-node.html)
- [Collision Detector Node](https://docs.nav2.org/configuration/packages/collision_monitor/configuring-collision-detector-node.html)

---

返回 [Configuration Guide](../index.md)
