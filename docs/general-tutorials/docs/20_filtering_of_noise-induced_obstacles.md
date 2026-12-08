# 过滤噪声引起的障碍物

> 原文：[Filtering of Noise-Induced Obstacles](https://docs.nav2.org/tutorials/docs/filtering_of_noise-induced_obstacles.html)  
> 所属：[General Tutorials](../index.md)

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/filtering_of_noise_induced_obstacles/assets/title.png" alt="title.png" width="800">

## 概述

有噪声的传感器测量可能导致 `Voxel Layer` 或 `Obstacle Layer` 出错，从而在 costmap 上出现椒盐噪声。该噪声形成虚假障碍物，阻止机器人在地图上找到最优路径。上方图像同时展示了椒盐噪声与定位误差，但本层仅去除传感器噪声，不会去除与静态地图不对齐的定位 artifacts。

本教程说明如何配置由噪声引起的虚假障碍物过滤。该功能由 `DenoiseLayer` costmap 层插件提供，本文将启用并使用它。

## 要求

假定已安装或在本地构建 ROS 2、Gazebo 与 TurtleBot3 包。请确保 Nav2 项目已在本地完成构建，步骤见 [Build and Install](https://docs.nav2.org/development_guides/build_docs/index.html#build-instructions)。

## 教程步骤

### 1. 启用 Denoise Layer

Denoise Layer 是 Costmap2D 插件。可在 `nav2_params.yaml` 的 `plugins` 参数中添加 `denoise_layer` 以在 Costmap2D 中启用 `DenoiseLayer` 插件。可将其放在 `global_costmap` 和/或 `local_costmap` 中以过滤全局或局部地图上的噪声。DenoiseLayer 插件须定义以下参数：

- `plugin`：插件类型。本例为 `nav2_costmap_2d::DenoiseLayer`。

`DenoiseLayer` 支持的全部参数见 [Denoise Layer Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/denoise.html#denoise) 页面。

请注意，`DenoiseLayer` 通常应放在 inflation layer 之前，以防止对噪声引起的障碍物进行 inflation。此外，`DenoiseLayer` 仅处理 costmap 中的障碍物信息。值 `INSCRIBED_INFLATED_OBSTACLE`、`LETHAL_OBSTACLE` 以及可选的 `NO_INFORMATION` 将被解释为障碍物单元格。其他值的单元格在处理时解释为 `FREE_SPACE`（不会在 costmap 中被扭曲）。若障碍物单元格被识别为噪声，处理后将被替换为 `FREE_SPACE`。

要在全局与局部 costmap 上启用 `DenoiseLayer`，使用以下配置：

```
global_costmap:
  global_costmap:
    ros__parameters:
      ...
      plugins: ["static_layer", "obstacle_layer", "denoise_layer", "inflation_layer"]
      ...
      denoise_layer:
        plugin: "nav2_costmap_2d::DenoiseLayer"
        enabled: True
...
local_costmap:
  local_costmap:
    ros__parameters:
      ...
      plugins: ["voxel_layer", "denoise_layer", inflation_layer"]
      ...
      denoise_layer:
        plugin: "nav2_costmap_2d::DenoiseLayer"
        enabled: True

```

> **注意**  
> 成功过滤噪声的关键是理解噪声类型并选择正确的 `DenoiseLayer` 参数。默认参数侧重快速去除孤立障碍物。更严格地说，若相邻八个单元格中没有障碍物，则丢弃该障碍物。这在典型情况下应已足够。

若某传感器产生相互关联的噪声障碍物，且世界中不太可能存在小障碍物，可去除小障碍物组。要为此类情况配置 `DenoiseLayer` 并理解其工作原理，请参阅 [工作原理](#工作原理) 一节。

> **警告**  
> 谨慎使用该插件过滤全局 costmap。它可能带来性能问题。例如，对通常测距较远（20 米以上）的激光雷达，更新窗口可能很大，使处理时间不可接受。作为应用设计者，值得考虑这一点。

### 2. 运行 Nav2 栈

在全局/局部 costmap 启用 Denoise Layer 后，按 [Getting Started](https://docs.nav2.org/getting_started/index.html#getting-started) 启动 Nav2 栈：

```
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False

```

并检查过滤器是否正常工作：在默认参数下，costmap 上不应残留孤立障碍物。可在 RViz 主窗口显示局部与全局 costmap 并去除多余粒子后检查（如本教程顶部所示）。

## 工作原理

该插件基于两种算法。

当参数 `minimal_group_size` = 2 时，启用第一种算法。它使用下图内核（若 `group_connectivity_type` = 4 则用左图，= 8 则用右图）对 costmap 应用 [erosion](https://docs.opencv.org/3.4/db/df6/tutorial_erosion_dilatation.html) 函数。内核中白色像素表示使用该值，黑色表示忽略。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/filtering_of_noise_induced_obstacles/assets/3x3_kernels.png" alt="3x3_kernels.png" width="800">

erosion 函数的结果生成 neighbors 图像。内核在 costmap 上的每个可能位置对应 neighbors 图像中的一个像素。该像素值等于掩码白色像素对应的 4/8 个 costmap 像素的最大值。换言之，若附近有障碍物，neighbors 图像像素等于障碍物码，否则为自由空间码。之后，neighbors 图像上对应自由空间码的障碍物将被移除。

该过程如下所示。图像左侧为 costmap，右侧为 neighbors 图像。白色像素为自由空间，黑色为障碍物，`group_connectivity_type` = 4。动画末尾标记的障碍物将被移除。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/filtering_of_noise_induced_obstacles/assets/dilate.gif" alt="dilate.gif" width="800">

当参数 `minimal_group_size` > 2 时，执行第二种算法。这是广义方案，可去除相邻障碍物总数小于 `minimal_group_size` 的障碍物组。算法对相邻障碍物进行分割，单元格连通类型由 `group_connectivity_type` 决定，然后计算每段大小，小于 `minimal_group_size` 的障碍物段替换为空单元格。该算法比第一种慢约 10 倍，请谨慎使用且仅在必要时使用。其执行时间取决于处理地图片段的大小（与 `minimal_group_size` 的值无关）。

下面动画演示该算法（`group_connectivity_type` = 8）。动画末尾标记的障碍物将被移除（大小小于 3 的组）。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/filtering_of_noise_induced_obstacles/assets/connected_components.gif" alt="connected_components.gif" width="800">
