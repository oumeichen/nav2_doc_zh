# 使用 Nav2 Costmap 进行 AI 深度估计

> 原文：[AI Depth Estimation with Nav2 Costmap](https://docs.nav2.org/tutorials/docs/depth_ai_integration.html)  
> 所属：[General Tutorials](../index.md)

[▶ 观看视频](https://www.youtube.com/watch?v=QDN1uA71su4)

## 概述

传统 3D 导航通常需要 LiDAR 或 Stereo/RGB-D 深度相机等昂贵硬件。此管道允许标准单目相机（本示例中为 USB 相机）通过利用 AI 模型从 2D 图像估计深度来像深度传感器一样工作。生成的深度图像随后转换为 Nav2 可用作 Voxel costmap 层进行避障和路径规划的 PointCloud2 消息，使机器人能够以经济高效的方式导航。

### 什么是 Depth Anything 3 AI 模型？

Depth Anything 3 (DA3) 是一个 AI 模型，从任意数量的视觉输入（有或没有已知相机位姿）预测空间一致的几何结构。[更多详情](https://arxiv.org/abs/2511.10647)。在本教程中，我们使用 Depth Anything 3 的 ROS 2 实现 [[2]](#repo-link)，它提供 ROS 2 composable node 来运行 DA3 模型的推理。附图显示 RViz2 的两个图像视图，一个显示 Color Image topic，另一个显示 DA3 ROS2 Node 发布的 Depth Image topic。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/depth_ai_integration/assets/depth_ai_nav2_costmap.png" alt="depth_ai_nav2_costmap.png" width="800">

### 图像处理管道

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/depth_ai_integration/assets/depth_ai_data_pipeline.png" alt="depth_ai_data_pipeline.png" width="800">

数据按顺序流经五个独立步骤：

- **USB Cam Node**：从物理相机捕获原始 RGB 视频流。这可以轻松替换为来自任何来源的相机，不仅限于 USB 相机。
- **Crop Decimate Node**：裁剪或跳过像素以移除不需要的外围数据并节省处理能力。
- **Resize Node**：将图像缩小到 AI 模型所需的确切输入尺寸。
- **Depth Anything V3 Node**：处理 2D 图像并计算估计的深度图。
- **Point Cloud Projection**：将 2D 深度图转换为 Nav2 原生理解的 3D 点云 (sensor_msgs/msg/PointCloud2)。

> **注意**  
> 在本教程中，我们使用 Depth Anything V3 TensorRT ROS 2 包来运行 DA3 模型的推理。该模型已提供深度估计和点云投影功能，因此我们已注释掉 pointcloud node。若使用不同模型，只需配置 nav2_depth_estimation_ai 包中节点的所需参数并启动管道即可。

## 环境要求

开始之前，请确保已建立以下硬件和软件基线：

**硬件**

- 机器人：运行 ROS 2 和 Nav2 的实体 TurtleBot 3（Burger、Waffle 或 Custom 设置）
- 相机：任何标准的、Linux 兼容的单目 USB RGB 相机
- 计算主机：安装在机器人上的边缘计算机（例如 NVIDIA Jetson 或 x86 笔记本电脑），最好配备 CUDA 兼容 GPU 以在功能帧率下运行 AI 模型

**软件**

- 已成功完成 [Navigating with a Physical TurtleBot 3](01_navigation2_on_real_turtlebot3.md) 官方教程
- 在按照教程步骤操作前，使用官方 [camera calibration tutorial](21_camera_calibration.md) 校准相机

## 教程步骤

我们需要安装核心图像处理栈以及专门的 TensorRT 加速 Depth Anything V3 ROS 2 包。

### 1. 安装核心依赖

在机器人的主计算机上运行以下命令以安装基础 ROS 2 感知包：

```
sudo apt update
sudo apt install ros-$ROS_DISTRO-image-proc ros-$ROS_DISTRO-depth-image-proc ros-$ROS_DISTRO-usb-cam
```

### 2. 构建 Depth Anything V3 包

导航到您的工作空间，克隆 TensorRT Depth Anything 栈并构建：

```
cd ~/ros2_ws/src
git clone https://github.com/ika-rwth-aachen/ros2-depth-anything-v3-trt.git
git clone https://github.com/ros-navigation/navigation2.ai.git

# Resolve any missing package-level dependencies
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y

# Build the packages with optimization flags enabled
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

### 3. 模型权重准备

管道需要编译的 ONNX 模型权重来计算深度图。您可以从以下选项中选择：

- 从 [Huggingface](https://huggingface.co/TillBeemelmanns/Depth-Anything-V3-ONNX) 下载 ONNX 文件
- 按照[此处](https://github.com/ika-rwth-aachen/ros2-depth-anything-v3-trt/blob/main/onnx/README.md)的说明生成 ONNX

您可以将此文件放在任何合适的位置，例如 `depth_anything_v3/models/`，但请记住在[下面](#4-配置参数)所示的 `nav2_depth_ai_params.yaml` 文件中修改此路径。

### 4. 配置参数

现在，您需要在 `nav2_depth_estimation_ai` 包的 `nav2_depth_ai_params.yaml` 文件中配置用于处理管道的节点参数。

#### USB Cam Node 参数

> **注意**  
> 根据需要替换为您的传感器驱动（即 realsense）

```
usb_cam:
  ros__parameters:
    video_device: /dev/video0
    image_width: 640
    image_height: 480
    pixel_format: mjpeg2rgb
    frame_rate: 30.0
```

#### Crop Decimate Node 参数

> **注意**  
> 此节点用于裁剪图像，根据需要更新参数

```
crop_decimate:
 ros__parameters:
   x_offset: 0
   y_offset: 0
   width: 640
   height: 480
   decimation_x: 1
   decimation_y: 1
```

#### 调整图像大小的参数

此处我们使用 Depth Anything V3 模型，它以以下输入图像参数导出为 ONNX：

```
resize:
  ros__parameters:
    width: 504
    height: 280
```

#### Depth Anything V3 参数

> **注意**  
> 这些参数需要为 Depth Anything V3 AI 模型配置

```
depth_anything_v3:
  ros__parameters:
    # Model configuration
    onnx_path: "$(find-pkg-share depth_anything_v3)/models/DA3METRIC-LARGE.onnx"
    precision: "fp16"  # fp16 or fp32

    # Debug configuration
    enable_debug: false
    debug_colormap: "JET"  # JET, HOT, COOL, SPRING, SUMMER, AUTUMN, WINTER, BONE, GRAY, HSV, PARULA, PLASMA, INFERNO, VIRIDIS, MAGMA, CIVIDIS
    debug_filepath: "/tmp/depth_anything_v3_debug/"
    write_colormap: false
    debug_colormap_min_depth: 0.0    # Minimum depth value for colormap visualization
    debug_colormap_max_depth: 50.0   # Maximum depth value for colormap visualization
    sky_threshold: 0.3               # Threshold for sky classification (lower = more sky)
    sky_depth_cap: 200.0             # Maximum depth value to fill sky regions

    # Point cloud downsampling (1 = no downsampling, 10 = every 10th point)
    point_cloud_downsample_factor: 2

    # Point cloud colorization with RGB from input image
    colorize_point_cloud: true  # Set to true to publish RGB point cloud instead of XYZ only
```

#### 从深度图像投影点的 Point Cloud Node

> **注意**  
> 若希望输出点云，请取消注释。在本示例中，我们使用 depth_anything_v3 node 的点云。

```
pointcloud:
  ros__parameters:
    image_transport: "raw"  # "raw" or "compressed"
    depth_image_transport: "raw"  # "raw" or "compressed"
    queue_size: 10
    invalid_depth: 0.0  # Depth value to use for invalid points (e.g., sky)
    colorize: true  # Set to true to publish RGB point cloud instead of XYZ only
    exact_sync: true  # Set to true to use exact sync, false for approximate synchronization
```

#### Voxel Costmap Nav2

要将此点云与 Nav2 Voxel Costmap Layer 集成，请在 Nav2 Params 文件中配置参数。

```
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
      robot_radius: 0.15
      plugins: ["voxel_layer", "inflation_layer"]

      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        enabled: true
        publish_voxel_map: true
        origin_z: 0.0
        z_resolution: 0.05
        z_voxels: 16
        max_obstacle_height: 2.0
        mark_threshold: 0
        observation_sources: pointcloud

        pointcloud:
          topic: /pipeline/points
          data_type: "PointCloud2"
          max_obstacle_height: 2.0
          min_obstacle_height: 0.2  # Ignores reflections/noise on the floor
          obstacle_max_range: 8.0    # Maximum reliable distance for AI depth
          obstacle_min_range: 0.0
          raytrace_max_range: 6.0
          raytrace_min_range: 0.0
          clearing: True
          marking: True

      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        inflation_radius: 0.5
        cost_scaling_factor: 5.0
```

### 5. 启动管道

最后，使用提供的 launch 文件启动整个管道：

```
ros2 launch nav2_depth_estimation_ai depth_estimation_pipeline_launch.py
```

> **注意**  
> 这将启动相机 node（若尚未使用），通过 DA3 模型使用管道处理图像 topic，并发布生成的 PointCloud2 topic。Nav2 订阅此 topic 以添加 voxel costmap 层进行路径规划和避障。

若一切配置正确且正在运行，RViz2 中的结果应与下面视频中的演示匹配。

[▶ 观看视频](https://www.youtube.com/watch?v=QDN1uA71su4)

## 致谢

本教程是与 ROS 2 社区合作开发的。特别感谢在开发过程中提供见解和反馈的贡献者。

- [Depth Anything 3: Recovering the Visual Space from Any Views (arXiv:2511.10647)](https://arxiv.org/abs/2511.10647)
- [ika-rwth-aachen Depth Anything V3 TensorRT repository](https://github.com/ika-rwth-aachen/ros2-depth-anything-v3-trt)
