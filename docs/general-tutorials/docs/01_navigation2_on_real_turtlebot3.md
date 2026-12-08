# 使用实体 TurtleBot 3 进行导航

> 原文：[Navigating with a Physical Turtlebot 3](https://docs.nav2.org/tutorials/docs/navigation2_on_real_turtlebot3.html)  
> 所属：[General Tutorials](../index.md)

[▶ 观看视频](https://www.youtube.com/watch?v=ZeCds7Sv-5Q)

## 概述

本教程介绍如何在实体 TurtleBot 3 机器人上使用 ROS 2 Nav2 进行控制与导航。完成本教程前，强烈建议先完成 [Getting Started](../../getting-started/index.md)，尤其是若你刚接触 ROS 与 Nav2。

本教程大约需要 1 小时，具体取决于你的 ROS 经验、机器人经验以及所用计算机系统。

## 环境要求

你需要安装 Nav2 与 Turtlebot3。若尚未安装，请按照 [Getting Started](../../getting-started/index.md) 操作。

Turtlebot3 软件可通过以下方式安装，或参考 [turtlebot3 仓库](https://github.com/ROBOTIS-GIT/turtlebot3)：

首先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash
```

然后安装 Turtlebot3 软件包：

```
sudo apt install ros-$ROS_DISTRO-turtlebot3 ros-$ROS_DISTRO-turtlebot3-msgs ros-$ROS_DISTRO-turtlebot3-bringup
```

## 教程步骤

### 0 - 设置环境变量

在本教程中，每次打开新终端时，请先运行以下命令：

- `source /opt/ros/<ros2-distro>/setup.bash`
- `export TURTLEBOT3_MODEL=waffle`

### 1 - 启动 TurtleBot 3

你需要启动机器人接口，例如：

`ros2 launch turtlebot3_bringup robot.launch.py use_sim_time:=False`

### 2 - 启动 Nav2

你需要已有目标环境的地图，或通过 SLAM 实时建图。

若感兴趣，可参考用例教程 [Navigating while Mapping (SLAM)](02_navigation2_with_slam.md)，了解如何将 Nav2 与 SLAM 配合使用。

所需文件：

- `your-map.map`
- `your-map.yaml`

`<your_map>.yaml` 是我们提供给 Nav2 的地图配置文件。其中包含地图分辨率、障碍物与自由空间的阈值，以及地图文件路径。请确保这些值正确。关于 `map.yaml` 的更多信息见 [此处](http://wiki.ros.org/map_server)。

启动 Nav2。若设置 `autostart:=False`，需要在 RViz 中点击 Start 按钮来初始化节点。请确保 `use_sim_time` 设为 `False`，因为我们要使用系统时间，而不是 Gazebo 的仿真时间。

`ros2 launch nav2_bringup bringup_launch.py use_sim_time:=False autostart:=False map:=/path/to/your-map.yaml`

注意：别忘了将 `/path/to/your-map.yaml` 改为 `your-map.yaml` 的实际路径。

### 3 - 启动 RViz

使用预定义配置文件启动 RViz：

`ros2 run rviz2 rviz2 -d $(ros2 pkg prefix nav2_bringup)/share/nav2_bringup/rviz/nav2_default_view.rviz`

此时你应能在 RViz 中央看到 Turtlebot 3 机器人模型的阴影。若将 `auto_start` 参数设为 `false`，请点击左下角 Start 按钮。随后地图应出现在 RViz 中。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_on_real_turtlebot3/assets/rviz_after_launch_view.png" alt="rviz_after_launch_view.png" width="800">

</p>

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_on_real_turtlebot3/assets/rviz_slam_map_view.png" alt="rviz_slam_map_view.png" width="800">

</p>

### 4 - 初始化 TurtleBot 3 位姿

首先确定机器人在地图上的位置，查看机器人在房间中的实际位置。

在 RViz 中设置机器人位姿。点击 **2D Pose Estimate** 按钮，并在地图上指出机器人位置。绿色箭头方向即 Turtlebot 的朝向。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_on_real_turtlebot3/assets/rviz_set_initial_pose.png" alt="rviz_set_initial_pose.png" width="800">

</p>

此时 Turtlebot 的 3D 模型应移动到该位置。估计位置存在少量误差通常是可以接受的。

### 5 - 发送目标位姿

在地图上为 Turtlebot 选择一个目标位置。你可以使用 **Nav2 Goal** 或 **GoalTool** 按钮发送目标位置与目标朝向。

注意：**Nav2 Goal** 按钮通过 ROS 2 Action 发送目标，**GoalTool** 则将目标发布到 topic。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_on_real_turtlebot3/assets/rviz_send_goal.png" alt="rviz_send_goal.png" width="800">

</p>

定义目标位姿后，Nav2 会规划全局路径并开始引导机器人在地图上移动。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_on_real_turtlebot3/assets/rviz_robot_navigating.png" alt="rviz_robot_navigating.png" width="800">

</p>

现在，你应能看到 Turtlebot 3 在房间中朝目标位置移动。参见上方视频。
