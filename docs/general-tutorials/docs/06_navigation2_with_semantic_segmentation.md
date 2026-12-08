# 使用语义分割进行导航（Nvidia Jetson）

> 原文：[Navigating with Semantic Segmentation (Nvidia Jetson)](https://docs.nav2.org/tutorials/docs/navigation2_with_semantic_segmentation.html)  
> 所属：[General Tutorials](../index.md)

## 概述

本教程演示如何在 costmap 中使用 semantic segmentation 与立体相机，采用自定义 [semantic_segmentation_layer plugin](https://github.com/kiwicampus/semantic_segmentation_layer) 以及适用于 Gazebo Baylands 世界的预训练分割模型。本文由 [robot.com](https://robot.com/) 的 Pedro Gonzalez 撰写。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_semantic_segmentation/assets/video.gif" alt="video.gif" width="800">

</p>

## 环境要求

假设已安装或本地构建 ROS 2 与 Nav2 相关软件包。此外，你还需要：

```
source /opt/ros/<ros2-distro>/setup.bash
sudo apt install ros-$ROS_DISTRO-nav2-minimal-tb4*
sudo apt install ros-$ROS_DISTRO-ros-gz-sim
sudo apt install ros-$ROS_DISTRO-ros-gz-interfaces
```

你还需要编译 semantic_segmentation_layer 软件包。将其克隆到 ROS 2 工作空间 source，checkout 到对应分支并构建：

```
# on your workspace source replace rolling with your ROS distro. branches are available for humble, jazzy and rolling.
git clone -b rolling https://github.com/kiwicampus/semantic_segmentation_layer.git
cd <your workspace path>
colcon build --symlink-install # on your workspace path
```

本教程代码托管于 [nav2_semantic_segmentation_demo](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_semantic_segmentation_demo) 目录。强烈建议你在搭建开发环境时克隆并构建这些软件包。

最后，你还需要：

- **ONNX Runtime**：用于运行 semantic segmentation model 推理
- **OpenCV**：用于图像处理

这些依赖将在教程中安装。

> **注意**  
> semantic segmentation layer plugin 目前要求 depth 与 color 图像完全对齐，例如来自 stereo 或 depth 相机。不过，也可使用基于 AI 的 depth estimator 从 monocular 相机生成 depth。

## Semantic Segmentation 概述

### 什么是 Semantic Segmentation？

Semantic segmentation 是一项计算机视觉任务，为图像中每个像素分配 class label。与使用 bounding box 识别并定位物体的 object detection 不同，semantic segmentation 提供像素级场景理解。

现代 semantic segmentation 通常使用深度学习解决，具体为 convolutional neural network（CNN）或 vision transformer。这些模型在大规模已标注图像数据集上训练，每个像素都有对应 class label。训练期间，模型学习识别区分不同 class 的模式与特征（例如草地纹理 vs. 人行道平滑表面）。常见架构包括 U-Net、DDRNet 与 SegFormer。

如上所述，本教程包含预训练 model，因此可跳过训练部分，直接进入与 Nav2 的集成。若你想训练自己的 model，可使用 [Simple Segmentation Toolkit](https://github.com/pepisg/simple_segmentation_toolkit) 轻松原型化，并支持基于 SAM 的 auto-labeling（无需手动标注）。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_semantic_segmentation/assets/segmentation_example.png" alt="segmentation_example.png" width="800">

</p>

训练完成后，semantic segmentation model 的输出通常是与原图同尺寸的图像，每个像素保存其属于各 class 的概率。例如，本教程提供的 model 有 3 个 class：sidewalk、grass 与 background；因此 raw output 是 3 通道 tensor，每个通道对应像素属于该 class 的概率。注意，class 更多的 model（例如 100 个 class）会输出 100 通道 tensor。最终会为每个像素选择概率最高的 class，并将该 class 的概率作为 confidence 值。该逻辑通常在 inference 下游执行，本教程中由 ROS 2 semantic segmentation 节点完成。

理想情况下，被选 class 的 confidence 应为 1，其他 class 为 0；但这很少发生。confidence 较低的像素通常对应可能错误的分类。因此，class 与 confidence 都是决定像素 cost 的重要输入，semantic segmentation layer 会同时考虑两者。详细说明见其 [README](https://github.com/kiwicampus/semantic_segmentation_layer)。

## 教程步骤

### 0 - 设置仿真环境

要使用 semantic segmentation 导航，首先需要搭建带 camera 传感器的仿真环境。本教程使用 Gazebo 中的 Baylands 户外世界与 TurtleBot 4 机器人。一切已在 [nav2_semantic_segmentation_demo](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_semantic_segmentation_demo) 目录中配置好，因此若尚未克隆，请克隆并构建：

```
# On your workspace source folder
git clone https://github.com/ros-navigation/navigation2_tutorials.git
cd <your workspace path>
colcon build --symlink-install --packages-up-to semantic_segmentation_sim

source install/setup.bash
```

测试仿真是否能正确启动：

```
ros2 launch semantic_segmentation_sim simulation_launch.py headless:=0
```

你应看到 Gazebo 启动，TurtleBot 4 出现在 Baylands 世界中。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_semantic_segmentation/assets/gazebo_baylands.png" alt="gazebo_baylands.png" width="800">

</p>

### 1 - 设置 Semantic Segmentation 推理节点

semantic segmentation 节点使用 ONNX model 对 camera 图像进行实时 inference。它订阅 camera 图像，运行 inference，并发布 segmentation mask、confidence map 与 label 信息。

要运行 semantic segmentation 节点，需要安装 semantic_segmentation_node 软件包 [requirements.txt](https://github.com/ros-navigation/navigation2_tutorials/blob/master/nav2_semantic_segmentation_demo/semantic_segmentation_node/requirements.txt) 中的依赖：

```
pip install -r <your workspace path>/src/navigation2_tutorials/nav2_semantic_segmentation_demo/semantic_segmentation_node/requirements.txt --break-system-packages
```

segmentation 节点通过 ontology YAML 文件配置，该文件定义：

- **Classes to detect**：每个 class 有名称与可视化颜色。class 定义顺序应与 model 输出一致。0 始终为 background class。
- **Model settings**：Device（CPU/CUDA）、图像预处理参数。为兼容性我们使用 CPU inference；若有 GPU，可安装 [onnxruntime-gpu](https://onnxruntime.ai/docs/execution-providers/CUDA-ExecutionProvider.html#requirements) 及其依赖，并将 device 设为 cuda。

示例配置文件（`config/ontology.yaml`）：

```
ontology:
  classes:
    - name: sidewalk
      color: [255, 0, 0]  # BGR format
    - name: grass
      color: [0, 255, 0]  # BGR format

model:
  device: cpu  # cuda or cpu
```

节点发布多个 topic：

- `/segmentation/mask`：Segmentation mask 图像（mono8，像素值 = class ID）
- `/segmentation/confidence`：Confidence map（mono8，0–255）
- `/segmentation/label_info`：包含 class 元数据的 label 信息消息
- `/segmentation/overlay`：在原图上显示 segmentation 的可视化 overlay（可选）

在仿真运行时启动 segmentation 节点：

```
ros2 run semantic_segmentation_node segmentation_node
```

验证 segmentation topic 是否在发布：

```
ros2 topic list | grep segmentation
ros2 topic echo /segmentation/label_info --once
```

你应看到包含 ontology 中定义 class 的 label 信息消息。

### 2 - 配置 Nav2 使用 Semantic Segmentation Layer

现在需要配置 Nav2，在其 costmap 中使用 semantic segmentation layer。这包括将该 layer plugin 添加到 global 与 local costmap，并为不同 segmentation class 配置 cost 分配。关键参数包括：

- **Observation Sources**：定义订阅哪些 camera/segmentation topic
- **Class Types**：定义地形类别（traversable、intermediate、danger）
- **Cost Assignment**：将 semantic class 映射到 navigation cost
- **Temporal Parameters**：控制 observation 在 costmap 中保留多久

目前，costmap plugin 仅适用于来自 stereo camera 的 pointcloud，这些 pointcloud 与 color 图像对齐，因此也与 segmentation mask 对齐。

local costmap 配置示例：

```
local_costmap:
  local_costmap:
    ros__parameters:
      plugins: ["semantic_segmentation_layer", "inflation_layer"]
      semantic_segmentation_layer:
        plugin: "semantic_segmentation_layer::SemanticSegmentationLayer"
        enabled: True
        observation_sources: camera
        camera:
          segmentation_topic: "/segmentation/mask"
          confidence_topic: "/segmentation/confidence"
          labels_topic: "/segmentation/label_info"
          pointcloud_topic: "/rgbd_camera/depth/points"
          max_obstacle_distance: 5.0
          min_obstacle_distance: 0.3
          tile_map_decay_time: 2.0
          class_types: ["traversable", "intermediate", "danger"]
          traversable:
            classes: ["sidewalk"]
            base_cost: 0
            max_cost: 0
          intermediate:
            classes: ["background"]
            base_cost: 127
            max_cost: 127
          danger:
            classes: ["grass"]
            base_cost: 254
            max_cost: 254
```

教程在 semantic_segmentation_sim 软件包中提供了预配置的 [nav2_params.yaml](https://github.com/ros-navigation/navigation2_tutorials/blob/master/nav2_semantic_segmentation_demo/semantic_segmentation_sim/config/nav2_params.yaml) 文件。你可将其用于自己的应用 costmap 配置。

### 3 - 一起运行全部组件

教程提供了完整 launch 文件，可同时启动仿真、semantic segmentation 节点与 Nav2 navigation 栈。运行 [segmentation_simulation_launch.py](https://github.com/ros-navigation/navigation2_tutorials/blob/master/nav2_semantic_segmentation_demo/semantic_segmentation_sim/launch/segmentation_simulation_launch.py) 即可：

```
ros2 launch semantic_segmentation_sim segmentation_simulation_launch.py
```

Baylands 仿真与 rviz 应会出现。你应能通过 rviz 发送 navigation goal，机器人会在 Baylands 世界中导航，优先选择 sidewalk 并避开 grass：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_semantic_segmentation/assets/demo.gif" alt="demo.gif" width="800">

</p>

为更好地观察 plugin 的行为，可在 rviz 中启用 segmentation tile map 可视化。这将显示每个 tile 的 segmentation observation pointcloud，并按 confidence 着色。关于 observation 如何在 costmap tile 上累积以及如何转换为每个 tile 的 cost，可参考 Layer 的 [README](https://github.com/kiwicampus/semantic_segmentation_layer) 中的图示说明。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_semantic_segmentation/assets/tile_map.gif" alt="tile_map.gif" width="800">

</p>

> **重要提示**  
> 为简化起见，本教程在 `map` 与 `odom` frame 之间发布 static transform。在真实应用中，你应使用 proper localization 系统（例如 GPS）来获取 `map` => `odom` transform。

## 结论

本教程演示了如何将 semantic segmentation 与 Nav2 集成，实现 terrain-aware navigation，使用了适用于 Gazebo Baylands 世界的预训练 model 与自定义 semantic segmentation layer plugin。

若要进一步探索，可使用 [Simple Segmentation Toolkit](https://github.com/pepisg/simple_segmentation_toolkit) 训练自己的 model，并根据应用调优 costmap 参数。

祝 terrain-aware 导航愉快！
