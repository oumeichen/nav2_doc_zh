# 配置机器人 Footprint

> 原文：[Setting Up the Robot's Footprint](https://docs.nav2.org/setup_guides/footprint/setup_footprint.html)  
> 所属：[Setup Guides](../index.md)

本指南说明如何为 Nav2 使用的 navigation algorithm 配置机器人 footprint。我们还将展示在本系列 setup guide 中一直搭建的仿真机器人 `sam_bot` 上的 footprint 配置示例，并在 RViz 中可视化 `sam_bot` 的 footprint 以确认配置正确。

## Footprint 简介

footprint 表示机器人投影到地面的 2D 轮廓，Nav2 主要用它避免规划过程中的碰撞。相关 algorithm 在计算路径或 plan 时，确保机器人不会与 costmap 中的障碍物发生碰撞。

footprint 通过 global 与 local costmap 的 `footprint` 或 `robot_radius` 参数配置（参见上一教程 [Setting Up Sensors Guide](../07_sensors/01_setup_sensors_gz.md)）。`footprint` 参数的值是一个有序 2D 点向量，以 `base_link` frame 为原点定义机器人 footprint；向量中第一个点与最后一个点连接成闭合轮廓的最后一条边。也可使用 `robot_radius` 参数，自动生成以 `base_link` 为中心的圆形 footprint。若配置中同时定义了 `footprint` 与 `robot_radius`，则使用 `footprint`。

> **参见**  
> 上一指南中的 [Configuring nav2_costmap_2d](../07_sensors/03_mapping_localization.md#configuring-nav2-costmap-2d) 一节说明了 costmap 基础参数的配置，请参阅该指南了解更多 costmap 配置细节。

对于 global costmap footprint，在 `robot_radius`（圆形）与 `footprint`（多边形）之间如何选择，取决于机器人、环境及将使用的 path planning algorithm。即使机器人非圆形，某些情况下圆形 footprint 也可接受。例如，[NavFn](https://docs.nav2.org/configuration/packages/configuring-navfn.html) 等 path planning algorithm 假设机器人为圆形（通过最大截面半径近似），且仅按 costmap grid cell 检测碰撞，因此不必精确勾勒机器人形状。另一方面，[Smac Planner 的 Hybrid-A*](https://docs.nav2.org/configuration/packages/configuring-smac-planner.html) 等 algorithm 在可能且必要时会对机器人多边形 footprint 进行 collision checking，此时使用多边形 footprint 更有用。另一例子：小型 RC car 在 warehouse 中运行，体积极小、无需精细机动，用最大截面半径近似是合理的省时优化。

对于 local costmap footprint，非圆形机器人通常使用 `footprint`（多边形）。不推荐的情况包括：计算资源不足以在多边形 footprint 上实现 collision avoidance algorithm；或机器人相对环境非常小、无需精确 collision avoidance，此时 local costmap 可使用 `robot_radius`（圆形）。但一般而言，local trajectory planner 应使用机器人实际的多边形 footprint。

此外，还可通过 costmap 的 `~/footprint` topic 随时间调整 footprint，以应对机器人状态变化（如 attached manipulator 运动、搬运 pallet 等改变机器人形状的动作）；planner 与 controller 将自动使用该多边形。

## 配置机器人 Footprint

本节将配置 `sam_bot` 的 footprint：local costmap 使用 `footprint`（多边形），global costmap 使用 `robot_radius`（圆形）。我们将使用 Nav2 默认配置文件，并修改 global 与 local costmap 的 footprint 参数。

> **注意**  
> `sam_bot` 完整源码见 [navigation2_tutorials](https://github.com/ros-navigation/navigation2_tutorials/tree/master/sam_bot_description) 仓库。

在 `config` 目录下创建 `nav2_params.yaml`，复制 [config/nav2_params.yaml](https://github.com/ros-navigation/navigation2_tutorials/blob/master/sam_bot_description/config/nav2_params.yaml) 的内容并粘贴到新文件中。该文件源自 Nav2 默认配置，但修改了 `footprint` 与 `robot_radius` 参数以匹配 `sam_bot` 形状。

> **参见**  
> Nav2 默认配置文件见官方 [Navigation2 仓库](https://github.com/ros-navigation/navigation2/blob/galactic/nav2_bringup/bringup/params/nav2_params.yaml)。

以下是 `nav2_params.yaml` 中定义 local costmap footprint 的代码片段。local costmap 的 `footprint` 参数已设为矩形 footprint，该矩形以 `sam_bot` 的 `base_link` frame 为中心。

```
resolution: 0.05
footprint: "[ [0.21, 0.195], [0.21, -0.195], [-0.21, -0.195], [-0.21, 0.195] ]"
plugins: ["voxel_layer", "inflation_layer"]

```

对于 global costmap，已将 `robot_radius` 设为与 `sam_bot` 尺寸匹配、以 `base_link` 为中心的圆形 footprint。修改的参数如下：

```
robot_radius: 0.3
resolution: 0.05

```

## 构建、运行与验证

现在确认 `sam_bot` 的 footprint 是否配置正确。

首先启动 [launch/display.launch.py](https://github.com/ros-navigation/navigation2_tutorials/blob/master/sam_bot_description/launch/display.launch.py)，以启动 robot state publisher、在 Gazebo 中 spawn `sam_bot`，并在 RViz 中可视化 `sam_bot` 及其 footprint。robot state publisher 发布 `sam_bot` URDF 中定义的 `base_link` => `sensors` transform，Gazebo 的 differential drive plugin 发布 `odom` => `base_link` transform。打开新终端，执行：

```
colcon build
. install/setup.bash
ros2 launch sam_bot_description display.launch.py

```

启动 `display.launch.py` 后，RViz 与 Gazebo 应打开。RViz 应无错误显示 `sam_bot`、其部件 frame 及 `odom` frame；Gazebo 应显示 `sam_bot`，以及可被其 lidar 检测到的 sphere 与 cube。

接下来，使用 `static_transform_publisher` 发布 `map` => `odom` transform。本指南中为简化 transform 发布与 footprint 可视化，将 `map` => `odom` 作为 static transform 发布。打开新终端，执行：

```
ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 map odom

```

`map` => `odom` transform 现应正在发布，`map` frame 应无错误添加到 RViz。

最后，使用刚创建的 `nav2_params.yaml` 配置文件及 `nav2_bringup` 内置 launch 文件 `navigation_launch.py` 启动 Nav2。打开新终端，执行：

```
ros2 launch nav2_bringup navigation_launch.py params_file:=<full/path/to/config/nav2_params.yaml>

```

此时应能在 RViz 中可视化 footprint，下一节将说明具体步骤。

## 在 RViz 中可视化 Footprint

要可视化 local costmap 的 footprint，点击 RViz 左下角 Add 按钮，在 `By topic` 标签页下选择 `/local_costmap/published_footprint` topic 的 `Polygon`，如下所示。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/footprint/assets/add_topic_local_costmap.png" alt="add_topic_local_costmap.png" width="800">

将 RViz 中的 fixed frame 设为 `odom`，应能看到 `sam_bot` 的矩形 footprint：

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/footprint/assets/polygon_footprint.png" alt="polygon_footprint.png" width="800">

对于 global costmap，点击 RViz 左下角 Add 按钮，进入 `By topic` 标签页，选择 `/global_costmap/published_footprint` topic 下的 `Polygon`，如下所示。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/footprint/assets/add_topic_global_costmap.png" alt="add_topic_global_costmap.png" width="800">

将 RViz 中的 fixed frame 设为 `map`，应能看到 `sam_bot` 的圆形 footprint：

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/footprint/assets/circular_footprint.png" alt="circular_footprint.png" width="800">

## 小结

本指南展示了如何为机器人配置圆形与多边形 footprint。footprint 对 Nav2 pathfinding algorithm 的运行至关重要。

作为演示，我们配置了 `sam_bot` 的 costmap footprint 参数：local costmap 使用贴合 `sam_bot` 形状的多边形 footprint，global costmap 使用圆形 footprint。最后，我们在 RViz 中可视化并确认了 local 与 global costmap 的 footprint。
