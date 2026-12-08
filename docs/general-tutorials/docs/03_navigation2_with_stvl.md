# 使用外部 Costmap 插件（STVL）

> 原文：[Using an External Costmap Plugin (STVL)](https://docs.nav2.org/tutorials/docs/navigation2_with_stvl.html)  
> 所属：[General Tutorials](../index.md)

[▶ 观看视频](https://www.youtube.com/watch?v=TGxb1OzgmNQ)

## 概述

本教程展示如何加载并使用外部插件。示例使用 [Spatio Temporal Voxel Layer](https://github.com/SteveMacenski/spatio_temporal_voxel_layer/)（STVL）costmap [pluginlib](http://wiki.ros.org/pluginlib/) 插件。STVL 是一个具有代表性的 pluginlib 插件，其他 costmap 插件以及 planner、controller、behavior 插件也可按相同流程配置。

完成本教程前，若条件允许，请先阅读前两个关于仿真与实体硬件导航的教程。本教程假设你已了解导航基础知识，并对 costmap 有基本理解。

> **注意**  
> 对于 2021 年 12 月之前的 Ubuntu 20.04 用户，OpenVDB 及其二进制文件与 `libjmalloc` 存在已知问题。若出现类似 `Could not load library LoadLibrary error: /usr/lib/x86_64-linux-gnu/libjemalloc.so.2: cannot allocate memory in static TLS block` 的错误，可通过 `export LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libjemalloc.so.2` 临时解决，直到 OpenVDB 发布新二进制文件。

## Costmap2D 与 STVL

Costmap 2D 是我们用来将传感器信息缓冲为全局视图的数据对象，机器人将据此创建规划与控制指令。在 Costmap2D 中，提供 pluginlib 插件接口，可在运行时加载自定义行为。基础实现中包含 Obstacle Layer、Voxel Layer、Static Layer 与 Inflation Layer 等 pluginlib 插件。

不过，这些只是基础实现提供的示例插件。Navigation2 中 Costmap2D 的另一个可用 pluginlib 插件是 STVL。

STVL 是另一个与 Voxel Layer 类似的 3D 感知插件。其工作原理的详细概述见 [该仓库](https://github.com/SteveMacenski/spatio_temporal_voxel_layer/)。它会将深度相机、声呐、激光雷达等 3D 数据缓冲到稀疏体素世界模型中，并根据传感器模型与时间衰减机制随时间移除体素。这对高度动态环境中的机器人尤其有用，并可将 3D 传感器处理的资源占用降低约 2 倍。STVL 也将 3D 激光雷达与雷达作为一等公民支持。STVL 的 ROSCon 演讲见 [该视频](https://vimeo.com/292699571)。

## 教程步骤

### 0 - 环境准备

请按照 [Getting Started](../../getting-started/index.md) 中的相同流程，安装并配置用于硬件测试或仿真的机器人。确保已安装 ROS 2、Navigation2 与 Gazebo。

### 1 - 安装 STVL

首先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash
```

STVL 可通过 ROS Build Farm 在 ROS 2 中安装：

```
sudo apt install ros-$ROS_DISTRO-spatio-temporal-voxel-layer
```

也可通过克隆仓库到 Navigation2 工作空间从源码构建：

```
git clone -b $ROS_DISTRO-devel git@github.com:stevemacenski/spatio_temporal_voxel_layer
```

### 1 - 修改 Navigation2 参数

STVL 与所有插件一样，是 Costmap2D 中的可选插件。Navigation2 中的 Costmap 插件通过各自 costmap 内的 `plugin_names` 与 `plugin_types` 变量加载。例如，以下配置会将 static layer 与 obstacle layer 插件分别加载为 `static_layer` 与 `obstacle_layer`：

```
global_costmap:
  global_costmap:
    ros__parameters:
      plugins: ["static_layer", "obstacle_layer"]
```

> **注意**  
> 从 Galactic 或更高版本开始，`plugin_names` 与 `plugin_types` 已被单个 `plugins` 字符串向量取代，用于指定插件名称。类型现在在 `plugin_name` 命名空间的 `plugin:` 字段中定义（例如 `plugin: MyPlugin::Plugin`）。代码块中的行内注释会帮助你理解这一点。

要加载 STVL 插件，需要添加新的插件名称与类型。例如，若应用需要 STVL layer 而不需要 obstacle layer，配置文件如下：

```
global_costmap:
  global_costmap:
    ros__parameters:
      plugins: ["static_layer", "stvl_layer"]
```

与 Voxel Layer 类似，注册插件后，可在 `stvl_layer` 命名空间下添加 STVL layer 的配置。一个完整描述的 STVL 配置示例如下：

```
stvl_layer:
  plugin: "spatio_temporal_voxel_layer/SpatioTemporalVoxelLayer"
  enabled: true
  voxel_decay: 15.
  decay_model: 0
  voxel_size: 0.05
  track_unknown_space: true
  unknown_threshold: 15
  mark_threshold: 0
  update_footprint_enabled: true
  combination_method: 1
  origin_z: 0.0
  publish_voxel_map: true
  transform_tolerance: 0.2
  mapping_mode: false
  map_save_duration: 60.0
  observation_sources: pointcloud
  pointcloud:
    data_type: PointCloud2
    topic: /intel_realsense_r200_depth/points
    marking: true
    clearing: true
    obstacle_range: 3.0
    min_obstacle_height: 0.0
    max_obstacle_height: 2.0
    expected_update_rate: 0.0
    observation_persistence: 0.0
    inf_is_valid: false
    filter: "voxel"
    voxel_min_points: 0
    clear_after_reading: true
    max_z: 7.0
    min_z: 0.1
    vertical_fov_angle: 0.8745
    horizontal_fov_angle: 1.048
    decay_acceleration: 15.0
    model_type: 0
```

请将上述文本（连同 `plugin_names` 与 `plugin_types` 注册部分）复制到 `nav2_params.yaml` 中，以在应用中启用 STVL。请同时修改 local costmap 与 global costmap。

注意：Navigation2 其他 server（如 planning、behavior、control）的 pluginlib 插件也可按相同方式设置。

### 2 - 启动 Navigation2

请按照 [Getting Started](../../getting-started/index.md) 中的相同流程，在 Gazebo 中启动带 Navigation2 的仿真机器人。此时 Navigation2 已使用 STVL 作为 3D 感知 costmap layer。

### 3 - RViz

在 RViz 中打开，并将 `publish_voxel_map: true` 时，可通过 `{local, global}_costmap/voxel_grid` topic 可视化底层数据结构的 3D 网格。建议在 RViz 中将 `PointCloud2` 的 Size 设为 voxel size，并将样式设为 `Boxes`、颜色设为中性色，以获得最佳可视化效果。
