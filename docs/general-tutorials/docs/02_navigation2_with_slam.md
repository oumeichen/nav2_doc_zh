# 边建图边导航（SLAM）

> 原文：[Navigating while Mapping (SLAM)](https://docs.nav2.org/tutorials/docs/navigation2_with_slam.html)  
> 所属：[General Tutorials](../index.md)

## 概述

本文介绍如何将 Nav2 与 SLAM 配合使用。以下步骤展示 ROS 2 用户如何生成 occupancy grid 地图，并使用 Nav2 驱动机器人移动。本教程适用于仿真与实体机器人，但此处以实体机器人为例完成。

完成本教程前，强烈建议先完成 [Getting Started](../../getting-started/index.md)，尤其是若你刚接触 ROS 与 Navigation2。

本教程使用 SLAM Toolbox。更多信息见 [SLAM Toolbox 的 ROSCon 演讲](https://vimeo.com/378682207)。

## 环境要求

你需要安装 Navigation2、Turtlebot3 与 SLAM Toolbox。若尚未安装，请按照 [Getting Started](../../getting-started/index.md) 操作。

首先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash
```

SLAM Toolbox 可通过以下方式安装：

```
sudo apt install ros-$ROS_DISTRO-slam-toolbox
```

或在工作空间中从源码构建：

```
git clone -b $ROS_DISTRO-devel git@github.com:stevemacenski/slam_toolbox.git
```

## 教程步骤

### 0 - 启动机器人接口

本教程使用 turtlebot3。Turtlebot3 软件可通过以下方式安装，或参考 [turtlebot3 仓库](https://github.com/ROBOTIS-GIT/turtlebot3)：

首先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash
```

然后安装 Turtlebot3 软件包：

```
sudo apt install ros-$ROS_DISTRO-turtlebot3 ros-$ROS_DISTRO-turtlebot3-msgs ros-$ROS_DISTRO-turtlebot3-bringup
```

若你使用其他机器人，请替换为对应机器人接口。通常包括 URDF 的 robot state publisher、仿真或实体机器人接口、控制器、安全节点等。

在本教程中，每次打开新终端时，请先运行以下命令：

- `source /opt/ros/<ros2-distro>/setup.bash`
- `export TURTLEBOT3_MODEL=waffle`

启动机器人接口与 robot state publisher，例如：

`ros2 launch turtlebot3_bringup robot.launch.py`

### 1 - 启动 Navigation2

启动 Navigation，但不启动 `nav2_amcl` 与 `nav2_map_server`。假设 SLAM 节点会发布 `/map` topic，并提供 `map->odom` 变换。

`ros2 launch nav2_bringup navigation_launch.py`

### 2 - 启动 SLAM

启动你选择的 SLAM 实现。确保它提供 `map->odom` 变换与 `/map` topic。运行 Rviz 并添加要可视化的 topic，例如 `/map`、`/tf`、`/laserscan` 等。本教程使用 [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox)。

`ros2 launch slam_toolbox online_async_launch.py`

### 3 - 使用 SLAM

通过 RViz 或 ROS 2 CLI 请求目标来移动机器人，例如：

```
ros2 topic pub /goal_pose geometry_msgs/PoseStamped "{header: {stamp: {sec: 0}, frame_id: 'map'}, pose: {position: {x: 0.2, y: 0.0, z: 0.0}, orientation: {w: 1.0}}}"
```

你应能看到地图实时更新！要将地图保存到文件：

`ros2 run nav2_map_server map_saver_cli -f ~/map`

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_slam/assets/navigation2_with_slam.gif" alt="navigation2_with_slam.gif" width="800">

</p>

### 4 - Getting Started 简化方式

若你只想在 turtlebot3 getting started 沙盒世界中运行 SLAM，我们也提供一种简单的 launch 配置来启用 SLAM。你无需分别启动接口、navigation 与 SLAM，可继续使用 `tb3_simulation_launch.py`，并将 `slam` 配置设为 `true`。上面给出的步骤假设你想在自己的机器人上运行 SLAM，因此接口与 navigation launch 文件是分开的；而在 `tb3_simulation_launch.py` 中，它们被合并在一起，便于测试。

```
ros2 launch nav2_bringup tb3_simulation_launch.py slam:=True
```
