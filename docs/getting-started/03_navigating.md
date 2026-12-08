# 导航（Navigating）

> 原文章节：[Navigating](https://docs.nav2.org/getting_started/index.html#navigating)  
> 所属：[Getting Started](index.md)

本章在已启动仿真的基础上，完成初始定位、下发目标，并观察机器人自主导航。

## 设置初始位姿

启动后，机器人一开始**并不知道自己在哪里**。默认情况下，Nav2 会等待你给出一个**近似的起始位姿**。

操作步骤：

1. 观察 Gazebo 世界中机器人的实际位置。
2. 在 RViz 地图上找到对应位置。
3. 点击 RViz 工具栏中的 **2D Pose Estimate**（2D 位姿估计）按钮。
4. 在地图对应位置**按下鼠标**放置起点。
5. **向前拖动**鼠标，设置机器人朝向（orientation）。

若使用目前的默认配置，机器人在 RViz 中的显示应大致如下：

<p align="center">
  

<img src="https://docs.nav2.org/rolling/getting_started/quickstart/assets/rviz/rviz_set_initial_pose.png" alt="rviz-set-initial-pose.png" width="800">

</p>

> **提示**  
> 初始位置不必绝对精确。Nav2 会在导航过程中不断修正定位。若不满意，可再次点击 **2D Pose Estimate** 重新设置。

## 确认系统就绪

设置初始位姿后：

- TF 变换树将变得完整；
- Nav2 将完全激活并进入可用状态；
- 你应能看到机器人本体以及用于定位的 **粒子云（particle cloud）**。

就绪后的 RViz 大致如下（可见代价地图、TF，以及 AMCL 粒子云）：

<p align="center">
  

<img src="https://docs.nav2.org/rolling/getting_started/quickstart/assets/rviz/navstack_ready.png" alt="navstack-ready.png" width="800">

</p>

## 发送导航目标

1. 点击工具栏中的 **Navigation2 Goal**（导航目标）按钮。  
   （原文写作 “Navigaton2 Goal”，为拼写笔误，实际按钮名为 **Navigation2 Goal**。）
2. 在地图上选择目标位置，并可同样拖动以设置目标朝向。

该操作会通过 **Action Server** 调用 **BT Navigator（行为树导航器）**，使机器人前往该目标。

你可以通过 RViz 左下角 **Navigation 2** 插件中的按钮，**暂停（Pause / Cancel）** 或 **重置（Reset）** 当前导航动作：

<p align="center">
  

<img src="https://docs.nav2.org/rolling/getting_started/quickstart/assets/rviz/navigate_to_pose.png" alt="navigate-to-pose.png" width="800">

</p>

## 观察机器人运动

设置目标后，观察机器人开始规划路径并运动。机器人会：

- 计算可行路径（全局 / 局部规划）；
- 控制底盘跟踪路径；
- 在运动过程中避障，并持续更新定位；
- 必要时触发恢复行为（recovery behaviors）。

下方为官方演示动图（GIF），展示 TurtleBot 3 在 Nav2 下导航（含恢复行为）的过程：

<p align="center">
  

<img src="https://docs.nav2.org/rolling/getting_started/quickstart/assets/navigation_with_recovery_behaviours.gif" alt="navigation_with_recovery_behaviours.gif" width="800">

</p>

> **说明**  
> 官方 Getting Started 页面以该 GIF 作为演示媒体（非独立视频文件）。可在预览或浏览器中直接播放。

## 操作速查

| 操作 | RViz 按钮 / 面板 | 作用 |
|------|------------------|------|
| 设置初始位姿 | **2D Pose Estimate** | 告诉 AMCL 机器人大致在哪里、朝向何处 |
| 发送导航目标 | **Navigation2 Goal** | 通过 BT Navigator 前往目标点 |
| 暂停 / 取消 | Navigation 2 面板 **Pause** | 暂停或取消当前导航动作 |
| 重置 | Navigation 2 面板 **Reset** | 重置当前导航动作 |

## 本节要点

1. 导航前必须先设置合理的初始位姿。
2. 初始位姿允许有误差，系统会在运行中细化估计。
3. 通过 **Navigation2 Goal** 下发目标后，即可观看完整导航流程。
4. 可用 Nav2 RViz 插件随时暂停或重置导航。

---

返回 [Getting Started](index.md) · 上一节：[运行示例](02_running_the_example.md) · 下一步：[Development Guides](../development-guides/index.md)
