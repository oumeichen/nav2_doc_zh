# 运行示例（Running the Example）

> 原文章节：[Running the Example](https://docs.nav2.org/getting_started/index.html#running-the-example)  
> 所属：[Getting Started](index.md)

本章将启动 Gazebo 仿真中的 TurtleBot 3，并一并拉起 Nav2 与 RViz。

## 打开终端

在图形界面中打开一个终端窗口。

## 设置环境变量

加载 ROS 2 环境，并设置部分**仅在 Iron 及更早版本（Gazebo Classic）**下需要的环境变量：

```bash
source /opt/ros/<ros2-distro>/setup.bash
export TURTLEBOT3_MODEL=waffle  # 仅 Iron 及更早 + Gazebo Classic 需要
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/opt/ros/$ROS_DISTRO/share/turtlebot3_gazebo/models  # 仅 Iron 及更早 + Gazebo Classic 需要
```

说明：

- 将 `<ros2-distro>` 替换为实际发行版，例如 `humble`、`jazzy`、`kilted`。
- `TURTLEBOT3_MODEL=waffle`：指定 TurtleBot 3 型号为 Waffle。
- `GAZEBO_MODEL_PATH`：将 TurtleBot 3 模型路径加入 Gazebo 模型搜索路径。
- 若使用 **Jazzy 及更新版本（Gazebo Modern）**，通常只需 `source` ROS 2 环境即可。

## 启动仿真与 Nav2

在同一终端中执行：

```bash
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False
```

> **注意**  
> `headless` 默认值为 `true`。若不设为 `False`，则不会启动 gzclient（三维可视化界面）。

## 启动内容说明

该 launch 文件会完成以下内容：

1. 启动 **Nav2**，并使用 **AMCL** 定位器，在仿真世界中运行。
2. 启动 **robot_state_publisher**，提供机器人坐标系变换（TF）。
3. 启动 **Gazebo**，并加载 TurtleBot 3 的 URDF。
4. 启动 **RViz** 可视化界面。

若一切正常，你将看到 RViz 与 Gazebo 的图形界面（下图为 Gazebo Classic；现代版 Gazebo 的界面观感基本一致）：

**RViz 启动后的初始界面（尚未 Startup / 地图未显示）：**

<p align="center">
  

<img src="https://docs.nav2.org/rolling/getting_started/quickstart/assets/rviz/rviz_not_started.png" alt="rviz-not-started.png" width="800">

</p>

**Gazebo 中的 TurtleBot 3 仿真世界：**

<p align="center">
  

<img src="https://docs.nav2.org/rolling/getting_started/quickstart/assets/gazebo/gazebo_turtlebot1.png" alt="gazebo_turtlebot1.png" width="800">

</p>

## 激活 Nav2

若系统未自动启动（autostart），请在 RViz **左下角**的 **Navigation 2** 面板中点击 **Startup** 按钮。

此操作会将 Nav2 切换到 **Active（激活）** 状态，界面应随之更新并显示地图，大致如下：

<p align="center">
  

<img src="https://docs.nav2.org/rolling/getting_started/quickstart/assets/rviz/rviz_initial.png" alt="rviz_initial.png" width="800">

</p>

此时：

- 地图（Map）已加载；
- Navigation 2 面板按钮可能变为 **Shutdown**（表示栈已激活）；
- 仍可能看到部分 Display 项带红色状态（例如尚未完成初始定位时的 TF / LaserScan），属正常现象，将在下一节设置初始位姿后改善。

## 小结

| 步骤 | 操作 |
|------|------|
| 1 | `source` ROS 2 环境 |
| 2 | （可选）设置 TurtleBot / Gazebo 相关环境变量 |
| 3 | 启动 `tb3_simulation_launch.py`，并设置 `headless:=False` |
| 4 | 如有需要，在 RViz 中点击 **Startup** |

启动成功后，请继续阅读 [导航](03_navigating.md)。

---

返回 [Getting Started](index.md) · 上一节：[安装](01_installation.md) · 下一节：[导航](03_navigating.md)
