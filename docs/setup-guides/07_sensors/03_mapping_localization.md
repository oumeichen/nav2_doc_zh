# Mapping 与 Localization

> 原文：[Mapping and Localization](https://docs.nav2.org/setup_guides/sensors/mapping_localization.html)  
> 所属：[Setup Guides](../index.md)

传感器配置完成后，即可利用传感器信息构建环境地图并在地图上定位机器人。`slam_toolbox` 包提供 ROS 2 下 2D Simultaneous Localization and Mapping（SLAM）的工具与能力，适用于潜在的大规模地图，也是 Nav2 官方支持的 SLAM 库之一；若需在机器人上运行 SLAM，推荐使用该包。除 `slam_toolbox` 外，localization 也可通过 `nav2_amcl` 包实现——它采用 Adaptive Monte Carlo Localization（AMCL）估计机器人在地图中的位姿。其他技术也可能可用，详见 Nav2 文档。

`slam_toolbox` 与 `nav2_amcl` 均使用 laser scan 传感器信息感知环境。因此，要验证它们能否访问 laser scan 读数，需确保订阅了发布 `sensor_msgs/LaserScan` 消息的正确 topic。可通过将 `scan_topic` 参数设为该消息的发布 topic 来配置。按惯例，`sensor_msgs/LaserScan` 消息发布到 `/scan` topic，因此 `scan_topic` 默认值为 `/scan`。回顾上一节：为 `sam_bot` 添加 lidar 时，我们将 lidar 发布 `sensor_msgs/LaserScan` 的 topic 设为 `/scan`。

完整配置参数的深入讨论不在本教程范围内，因其可能相当复杂。建议参阅下方链接中的官方文档。

> **参见**  
> `slam_toolbox` 完整配置参数列表见 [slam_toolbox GitHub 仓库](https://github.com/SteveMacenski/slam_toolbox#readme)。  
> `nav2_amcl` 完整配置参数及示例配置见 [AMCL Configuration Guide](https://docs.nav2.org/configuration/packages/configuring-amcl.html)。
>
> 也可参考 [(SLAM) Navigating While Mapping 指南](https://docs.nav2.org/tutorials/docs/navigation2_with_slam.html)，了解如何将 Nav2 与 SLAM 配合使用。可在 RViz 中可视化地图与机器人位姿，验证 `slam_toolbox` 与 `nav2_amcl` 是否配置正确，方式与上一节类似。

## Costmap 2D

costmap 2D 包利用传感器信息，以 occupancy grid 形式表示机器人环境。grid 中的 cell 存储 0–254 的 cost 值，表示经过该区域的代价。cost 为 0 表示 cell 空闲，254 表示 cell 被致命占用；中间值供 navigation algorithm 作为 potential field，引导机器人远离障碍物。Nav2 中的 costmap 通过 `nav2_costmap_2d` 包实现。

costmap 实现由多个 layer 组成，每层对 cell 总 cost 有特定贡献。该包包含以下 layer（基于 plugin，可定制并添加新 layer）：static layer、inflation layer、range layer、obstacle layer 和 voxel layer。static layer 表示 costmap 的地图部分，数据来自 `/map` topic 上的消息（如 SLAM 产生者）。obstacle layer 包含传感器检测到的物体，传感器可发布 `LaserScan` 和/或 `PointCloud2` 消息。voxel layer 与 obstacle layer 类似，同样可使用 `LaserScan` 和/或 `PointCloud2`，但处理的是 3D 数据。range layer 可纳入 sonar 与 infrared 传感器提供的信息。inflation layer 在致命障碍物周围增加 cost 值，使机器人因几何形状而避免驶入障碍物。下一小节将讨论 `nav2_costmap_2d` 各 layer 的基础配置。

各 layer 通过 plugin 接口集成到 costmap，若启用 inflation layer，则按用户指定的 [inflation radius](http://wiki.ros.org/costmap_2d/hydro/inflation) 进行 inflation。关于 costmap 概念的深入讨论，可参考 [ROS 1 costmap_2D 文档](http://wiki.ros.org/costmap_2d)。`nav2_costmap_2d` 包大体上是 ROS 1 navigation stack 版本的直接 ROS 2 移植，仅做了 ROS 2 支持所需的小改动及若干新 layer plugin。

### 配置 nav2_costmap_2d

本节展示 `nav2_costmap_2d` 的示例配置，使其使用 `sam_bot` lidar 传感器提供的信息。示例使用 static layer、obstacle layer、voxel layer 和 inflation layer；obstacle layer 与 voxel layer 均使用 lidar 发布到 `/scan` topic 的 `LaserScan` 消息，并设置若干基础参数以定义检测到的障碍物如何反映在 costmap 中。注意：该配置应包含在 Nav2 的配置文件中。

```
global_costmap:
  global_costmap:
    ros__parameters:
      update_frequency: 1.0
      publish_frequency: 1.0
      global_frame: map
      robot_base_frame: base_link
      robot_radius: 0.22
      resolution: 0.05
      track_unknown_space: false
      rolling_window: false
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: True
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        enabled: True
        observation_sources: scan
        scan:
          topic: /scan
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.55
      always_send_full_costmap: True

local_costmap:
  local_costmap:
    ros__parameters:
      update_frequency: 5.0
      publish_frequency: 2.0
      global_frame: odom
      robot_base_frame: base_link
      rolling_window: true
      width: 3
      height: 3
      resolution: 0.05
      robot_radius: 0.22
      plugins: ["voxel_layer", "inflation_layer"]
      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        enabled: True
        publish_voxel_map: True
        origin_z: 0.0
        z_resolution: 0.05
        z_voxels: 16
        max_obstacle_height: 2.0
        mark_threshold: 0
        observation_sources: scan
        scan:
          topic: /scan
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.55
      always_send_full_costmap: True

```

上述配置中，我们设置了两个 costmap 的参数：`global_costmap` 与 `local_costmap`。之所以配置两个 costmap，是因为 `global_costmap` 主要用于全图长期规划，而 `local_costmap` 用于短期规划与 collision avoidance。

所用 layer 在 `plugins` 参数中定义（`global_costmap` 见配置第 13 行，`local_costmap` 见第 48 行）。该值为映射 layer 名称列表，同时作为 layer 参数的 namespace（从第 13 行与第 49 行起）。注意：列表中每个 layer/namespace 必须有 `plugin` 参数（见第 14、17、31、50、66 行），以指定该 layer 加载的 plugin 类型。

对于 static layer（第 13–15 行），将 `map_subscribe_transient_local` 设为 `True`，用于设置 map topic 的 QoS。static layer 的另一重要参数是 `map_topic`，定义要订阅的 map topic；未定义时默认为 `/map`。

对于 obstacle layer（第 16–29 行），在 `observation_sources` 参数（第 19 行）中定义传感器源为 `scan`，其参数在第 21–29 行配置。`topic` 参数设为发布该传感器源的 topic，`data_type` 按所用传感器源设置。本配置中，obstacle layer 使用 lidar 发布到 `/scan` 的 `LaserScan`。

注意：obstacle layer 与 voxel layer 的 `data_type` 可使用 `LaserScan` 和/或 `PointCloud2`，默认值为 `LaserScan`。以下代码片段展示同时使用 `LaserScan` 与 `PointCloud2` 作为传感器源的示例，在配置物理机器人时可能特别有用：

```
obstacle_layer:
  plugin: "nav2_costmap_2d::ObstacleLayer"
  enabled: True
  observation_sources: scan pointcloud
  scan:
    topic: /scan
    data_type: "LaserScan"
  pointcloud:
    topic: /depth_camera/points
    data_type: "PointCloud2"

```

obstacle layer 的其他参数：`max_obstacle_height` 设置返回 occupancy grid 的传感器读数最大高度；最小高度可用 `min_obstacle_height` 设置（本配置未设置，默认为 0）。`clearing` 设置是否从 costmap 清除障碍物，清除通过 raytracing 完成；`raytrace_max_range` 与 `raytrace_min_range` 分别设置 raytrace 清除的最大与最小范围。`marking` 设置是否将插入的障碍物标记到 costmap；`obstacle_max_range` 与 `obstacle_min_range` 分别设置标记障碍物的最大与最小范围。

对于 inflation layer（第 31–34 行与第 67–70 行），`cost_scaling_factor` 设置 inflation radius 内的指数衰减因子；`inflation_radius` 定义致命障碍物周围的 inflation 半径。

对于 voxel layer（第 51–66 行），将 `publish_voxel_map` 设为 `True` 以启用 3D voxel grid 发布；`z_resolution` 定义高度方向 voxel 分辨率，`z_voxels` 定义每列 voxel 数量；`mark_threshold` 设置将 column 标记为 occupied 所需的最小 voxel 数。voxel layer 的 `observation_sources` 设为 `scan`，scan 参数（第 61–66 行）与 obstacle layer 类似。按 `topic` 与 `data_type` 配置，voxel layer 使用 lidar 发布到 `/scan` 的 `LaserScan`。

本配置未使用 range layer，但在你的机器人上可能有用。range layer 的基础参数包括 `topics`、`input_sensor_type` 和 `clear_on_max_reading`：`topics` 定义要订阅的 range topic；`input_sensor_type` 可设为 `ALL`、`VARIABLE` 或 `FIXED`；`clear_on_max_reading` 为布尔值，设置是否在 max range 时清除传感器读数。如需配置，请参阅下方链接中的配置指南。

> **参见**  
> 关于 `nav2_costmap_2d` 及 layer plugin 完整参数列表，见 [Costmap 2D Configuration Guide](https://docs.nav2.org/configuration/packages/configuring-costmaps.html)。

### 构建、运行与验证

首先启动 `display.launch.py`：它会启动 robot state publisher（提供 URDF 中 `base_link` => `sensors` 的 transform）、Gazebo（物理仿真，并通过 differential drive plugin 或 ekf_node 提供 `odom` => `base_link`），以及用于可视化机器人与传感器信息的 RViz。

然后启动 `slam_toolbox`，向 `/map` topic 发布并提供 `map` => `odom` transform。`map` => `odom` transform 是 Nav2 系统的核心要求之一；`/map` topic 上的消息将被 `global_costmap` 的 static layer 使用。

机器人描述、odometry 传感器及必要 transform 配置完成后，最后启动 Nav2 系统本身。本节仅探索 Nav2 的 costmap 生成系统；启动 Nav2 后，在 RViz 中可视化 costmap 以确认输出。

#### 启动 Description 节点、RViz 与 Gazebo

通过 launch 文件 `display.launch.py` 启动 Robot Description 节点、RViz 与 Gazebo。打开新终端，执行：

```
colcon build
. install/setup.bash
ros2 launch sam_bot_description display.launch.py

```

RViz 与 Gazebo 应已启动，`sam_bot` 出现在两者中。`base_link` => `sensors` transform 现由 `robot_state_publisher` 发布，`odom` => `base_link` transform 由 Gazebo plugin 发布；两个 transform 均应在 RViz 中无错误显示。

#### 启动 slam_toolbox

启动 `slam_toolbox` 前，请确保已安装该包：

```
sudo apt install ros-$ROS_DISTRO-slam-toolbox

```

使用包内置 launch 文件启动 `slam_toolbox` 的 `async_slam_toolbox_node`。打开新终端，执行：

```
ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true

```

`slam_toolbox` 现应向 `/map` topic 发布并提供 `map` => `odom` transform。

可在 RViz 中验证 `/map` topic 是否在发布：点击左下角 Add 按钮，进入 `By topic` 标签页，选择 `/map` topic 下的 `Map`。应能可视化 `/map` 上接收到的消息，如下所示。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/map.png" alt="map.png" width="800">

还可在新终端执行以下命令检查 transform 是否正确：

```
ros2 run tf2_tools view_frames

```

上述命令会生成 `frames.pdf`，显示当前 transform 树。你的 transform 树应类似于下图：

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/view_frames.png" alt="view_frames.png" width="800">

#### 启动 Nav2

首先确保已安装 Nav2 包：

```
sudo apt install ros-$ROS_DISTRO-navigation2
sudo apt install ros-$ROS_DISTRO-nav2-bringup

```

使用 `nav2_bringup` 内置 launch 文件 `navigation_launch.py` 启动 Nav2。打开新终端，执行：

```
ros2 launch nav2_bringup navigation_launch.py use_sim_time:=true

```

注意：上一小节讨论的 `nav2_costmap_2d` 参数已包含在 `navigation_launch.py` 的默认参数中；除 `nav2_costmap_2d` 外，还包含 Nav2 实现中其他节点的参数。

Nav2 正确配置并启动后，`/global_costmap` 与 `/local_costmap` topic 应已激活。

> **注意**  
> 要使 costmap 显示，请按以下顺序运行 3 条命令：
>
> - 启动 Description 节点、RViz 与 Gazebo — 等待全部启动完成
> - 启动 slam_toolbox — 在日志中等待 “Registering sensor”
> - 启动 Nav2 — 在日志中等待 “Creating bond timer”

#### 在 RViz 中可视化 Costmap

`global_costmap`、`local_costmap` 以及检测障碍物的 voxel 表示均可在 RViz 中可视化。

要可视化 `global_costmap`，点击 RViz 左下角 Add 按钮，进入 `By topic` 标签页，选择 `/global_costmap/costmap` topic 下的 `Map`。`global_costmap` 应显示在 RViz 中，如下所示；黑色区域表示机器人在 Gazebo 仿真世界中导航时应避开的区域。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/costmap_global_rviz.png" alt="costmap_global_rviz.png" width="800">

要可视化 `local_costmap`，选择 `/local_costmap/costmap` topic 下的 `Map`，并将 RViz 中的 `color scheme` 设为 `costmap`，效果应类似于下图。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/local_costmap_rviz.png" alt="local_costmap_rviz.png" width="800">

要可视化检测物体的 voxel 表示，打开新终端并执行：

```
ros2 run nav2_costmap_2d nav2_costmap_2d_markers voxel_grid:=/local_costmap/voxel_grid visualization_marker:=/my_marker

```

上述命令将 marker 发布 topic 设为 `/my_marker`。要在 RViz 中查看 marker，选择 `/my_marker` topic 下的 `Marker`，如下所示。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/add_my_marker.png" alt="add_my_marker.png" width="800">

然后将 RViz 中的 `fixed frame` 设为 `odom`，应能看到 RViz 中的 voxel，表示 Gazebo 世界中的 cube 与 sphere：

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/voxel_layer.png" alt="voxel_layer.png" width="800">

## 小结

在本节机器人配置指南中，我们讨论了传感器信息对 Nav2 相关任务的重要性，具体包括 mapping（SLAM）、localization（AMCL）与 perception（costmap）。随后，我们使用不同 layer 为 `nav2_costmap_2d` 包设置了基础配置，生成 global 与 local costmap，并在 RViz 中可视化以验证工作成果。
