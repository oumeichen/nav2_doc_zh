# 无激光雷达的视觉导航

> 原文：[Lidar-Free, Vision-Based Navigation](https://docs.nav2.org/tutorials/docs/using_isaac_perceptor.html)  
> 所属：[General Tutorials](../index.md)

本教程展示如何使用 NVIDIA Jetson、[Isaac ROS](https://developer.nvidia.com/isaac/ros)、[Isaac Perceptor](https://developer.nvidia.com/isaac/perceptor) 与 [NVIDIA Nova](https://nvidia-isaac-ros.github.io/nova/index.html) 技术，实现完全无需 LIDAR、主动深度传感器或其他测距模态的视觉导航。我们将仅依赖被动立体相机作为外感知源，实现避障、定位与建图——一种强大且高性价比的替代方案。所用脚本与资源见 [open-navigation/opennav_visual_navigation](https://github.com/open-navigation/opennav_visual_navigation)。

本教程将引导你理解视觉导航背后的基本概念，说明如何配置并启动支持视觉的 Nav2 栈，并最终在硬件上演示移动机器人执行自主安保巡逻。

无论你是在资源受限的嵌入式系统上开发，还是探索昂贵传感器套件的替代方案，本 walkthrough 都提供了在 NVIDIA Nova 参考平台（含立体相机与 Jetson AGX Orin）上，仅使用视觉感知部署高级自主导航的完整入门。

> **注意**  
> 视觉方案虽强大高效，但在某些环境中可能面临挑战。涉及玻璃表面、无特征走廊、薄障碍物、突然运动、振动，或在变化光照下长时间静止等场景，都可能影响性能。请认真评估视觉导航方案是否契合你应用的特定需求与条件，以确保最佳效果。

[▶ 观看视频](https://www.youtube.com/watch?v=axvemCE_lLE)

## 预备知识

本教程假设你拥有 NVIDIA Jetson（如 Orin NX 或 AGX Orin），以及与 Nova 参考平台兼容的立体相机传感器。本教程将使用 [Jetson AGX Orin](https://amzn.to/4k8jiQh) 驱动 [Segway Nova Carter](https://robotics.segway.com/nova-carter/) 机器人——该机器人由 NVIDIA 合作开发，用于视觉导航任务。不过，根据相机数量、分辨率与运行模型的 GPU 计算需求，其他 Jetson 产品也可能足够。将本教程技术应用到非 Nova 设计是可能的，可借鉴本教程中的通用概念与设计，但 NVIDIA 提供的 launch 文件与节点默认假设 Nova 平台，因此需要大量独立开发。

## 其他资源

- [在 Nova Carter 上为 Isaac Perceptor 重建 TensorRT Engine](isaac_perceptor/01_rebuilding_tensorrt_engine.md)

## 概念

导航通过融合传感器数据、环境 map 与任务意图，成功将机器人移动到最终目的地。主要组成部分包括 Path Planning、Control、Perception、Localization，以及将它们整合在一起的 Autonomy 系统。若想了解更多导航知识，请参阅 [Navigation Concepts](../../concepts/index.md)。

使用传感器数据的模块是 Perception 与 Localization。Planning 与 Control 使用这些子系统的衍生信息，例如机器人当前 pose 或潜在障碍物位置，但不直接使用原始数据。环境模型等结构将多传感器数据融合为与数据模态无关的表示，供 planning 与控制算法决策。在 Nav2 中，这通常是 Costmap 软件包，但也可能是 height map、voxel grid 等。

因此，对于 Visual Navigation，从 Lidar 与 Depth 导航转向 Vision 导航时，有两个主要领域需要调整：Perception 与 Localization。我们必须用视觉系统替换以下现有方案：

- **Data Acquisition**：从立体相机信息计算视差及衍生结果
- **Data Fusion**：将多路相机 feed 融合为供 planning 与 control 使用的环境模型
- **Mapping**：使用相机数据创建环境的全局一致视图
- **Localization**：在任务执行期间，利用全局一致的环境视图定位机器人

目前，Lidar 方案中这些任务分别由 Costmap2D、如 [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox) 或 Cartographer 的 SLAM 库，以及 AMCL 等全局定位器解决。

## NVIDIA 技术

NVIDIA 提供了替换现有 Lidar 导航方案所需的技术，这得益于 NVIDIA GPU 以及 Isaac ROS 与 Perceptor SDK 的能力。

**Data Acquisition**：

使用 Lidar 与 Depth 传感器获取深度相对直接。多数情况下，ROS driver 会连接传感器并以 Depth Image 或 PointCloud2 等标准格式提供深度数据。有时需要后处理以去除噪声或其他伪影，从而改善后续 3D 重建。

在 Vision 导航中，我们需要更多阶段来获取传感器数据以及 3D 重建所需的衍生结果，以构建全局路径规划与局部轨迹规划（control）所需的环境模型。

数据首先通过 Jetson 的 `libargus` 或传感器厂商提供的库，以低延迟、时间同步的方式获取，从而为 Visual mapping 与 localization 提供准确信息。这对视觉方案的良好性能至关重要，且支持多种传感器。随后使用 Isaac 的 `isaac_ros_ess` 估计视差，它计算 GPU 加速、基于深度学习的立体视差图像。最后，`isaac_ros_stereo_image_proc` 将视差图像转换为 Depth Image，供后续 3D 重建使用。

> **注意**  
> 若应用需要 pointcloud 而非 depth image 格式，`isaac_ros_stereo_image_proc` 也可计算 `PointCloud2`。

**Data Fusion**：

获得立体对的深度信息后，即可用于环境模型构建与更新，使 planning 与 control 能基于环境知识做出智能决策。虽然从定义上说，3D Reconstruction 方法不一定需要来自相机 feed 的深度信息，但大多数现代稳健方案都需要，因此需要 Isaac SDK 的深度估计 pipeline。

NVIDIA 提供了出色的 3D Reconstruction 方案 [NvBlox](https://github.com/nvidia-isaac/nvblox)。`NvBlox` 是 GPU 加速的 signed-distance field 库，可使用 voxel grid 生成环境模型。它可以接收来自多个立体相机对的 depth image，并填充 3D 环境表示。

它还可接受可选的 semantic segmentation mask，以检测场景中的人员、机器人或其他动态物体，并将其从环境模型更新中移除。这些动态障碍物随后会在更新末尾重新插入，以避免与动态障碍物相关的环境更新伪影，而无需昂贵的 clearing 逻辑。常见演示使用特定的人体分割模型，但任何训练用于分割任意数量 object class 的模型都可使用。

> **注意**  
> 在进行任何 visual navigation、数据采集或 visual navigation 数据融合之前，可能需要预先重新生成这些模型。常见错误信息及解决方案见 Troubleshooting 部分。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/isaac_perceptor/assets/isaac_ros_nvblox_nodegraph.png" alt="isaac_ros_nvblox_nodegraph.png" width="800">

</p>

NvBlox 模型作为 Costmap Layer Plugin 托管在 Costmap2D 软件包内，用于更新 occupancy grid 模型，供 planning 与 control 使用。Nav2 的未来更新可能允许原生使用 3D 环境模型，而不是降维处理，以满足移动操作与 traversibility 估计等需要 3D 碰撞检测的用例。

这消除了使用 Voxel Layer、Spatio-Temporal Voxel Layer、Obstacle Layer 或其他传感器处理 layer 来标记与清除 occupancy grid 数据的需要。

**Mapping**：

Mapping 对长期规划至关重要，用于理解环境并知道如何最优地从某点导航到空间中任意其他点。对于短期、当前视野内即可完成的空间导航任务，可能不需要预建 map；但大多数实际部署的应用要么 (1) 需要时间最优执行，不能因尝试错误路径而迷路，要么 (2) 运行在大空间中，目标 pose 通常无法从当前传感器数据直接建立路线。

[cuVSLAM](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_visual_slam/index.html) 用于 visual SLAM（VSLAM），从传感器数据创建并保存环境 map。这是纯视觉 mapping 方案，仅使用立体相机图像与 IMU 数据，通过立体特征匹配建图。由于在中等规模空间上 mapping 过程的计算需求，这会在遥控数据采集运行后离线完成。它完全替代 2D、3D 或其他类型的 Lidar-SLAM。

**Localization**：

`cuVSLAM` 也用于在 mapping 运行生成的 feature map 内进行运行时纯定位。在 Jetson AGX Orin 上，4 组立体相机对可超过 30 fps，更少相机时更快。

此外，Isaac ROS SDK 提供的 Visual Global Localization（cuVGL）工具，用于在 localization 运行开始时、尚未已知初始 pose 时识别初始起始 pose。它使用初始 pose 处的特征，与预建 map 匹配以一次性确定起始 pose，然后继续 cuVSLAM localization 会话——解决 kidnapped robot 问题。这将用于在启动 navigation 会话前设置机器人初始 pose。它也可在运行时使用，重新定位机器人，耗时不到 1 秒。

## 0. NVIDIA Jetson 设置

### Jetpack

若尚未安装最新 jetpack，请按以下说明操作。撰写本文时，当前版本为 Jetpack 6.2 与 Isaac 3.2。

若 Jetson 当前运行 Jetpack 6.0 或更高版本，请[使用 apt 升级指南升级至 Jetpack 6.2](https://docs.nvidia.com/jetson/jetpack/install-setup/index.html#upgrade-jetpack)。否则需要使用 [NVIDIA SDK Manager](https://developer.nvidia.com/sdk-manager) 升级，可在开发者计算机上以 docker 镜像或 debian 包形式运行。

> **注意**  
> 若使用 SDK Manager 升级，请确保 Jetson 用于 bootloading 的 USB-C 端口可访问。请使用该有线连接的 IP 地址，而非本地 WAN。

### Nova Init

若尚未设置，请按照[以下说明](https://nvidia-isaac-ros.github.io/nova/nova_init/index.html)安装并配置 Nova Init。

### Power Modes

若尚未设置为 Max Power Mode，建议现在设置，以充分利用 Jetson 性能。Power Mode 通过 `nvpmodel` 命令访问与控制，CPU/GPU 时钟通过 `jetsonclocks` 控制。以下命令会将 Jetson 设为 Max Power Mode，并将 CPU/GPU 时钟设为最高性能。

设置 CPU/GPU 时钟为最高：`sudo /usr/bin/jetson_clocks`

设置 Max Power Mode 以匹配功耗：`sudo nvpmodel -m 2`

通过运行 `sudo /usr/bin/jetson_clocks --show|tail -1` 与 `sudo /usr/bin/nvpmodel -q|head -1` 确认设置。

关于功耗、CPU/GPU 频率、风扇转速等的详细信息见 [https://docs.nvidia.com/jetson/archives/r35.1/DeveloperGuide/text/SD/PlatformPowerAndPerformance/JetsonOrinNxSeriesAndJetsonAgxOrinSeries.html](https://docs.nvidia.com/jetson/archives/r35.1/DeveloperGuide/text/SD/PlatformPowerAndPerformance/JetsonOrinNxSeriesAndJetsonAgxOrinSeries.html)

若应用受功率限制，请根据电源资源、计算需求与应用时长，考虑合适的 power setting。演示完成后可重新评估并针对需求优化。

### 兼容相机

有多种相机兼容此工作流。我们推荐 [Stereolabs ZED](https://www.stereolabs.com/) 相机，因其与 NVIDIA 生态原生集成且易用。Stereolabs 还提供强大的 Vision 与 Spatial AI SDK，可进一步用于增强视觉移动机器人的功能与智能。不过，[Leopard Imaging](https://leopardimaging.com/leopard-imaging-hawk-stereo-cameras/) 的立体相机也兼容且受支持。

由于 cuVSLAM 的时序约束，需要紧密集成与同步的相机才能获得准确结果，因此我们建议使用这些兼容选项。不过，若你想使用 NvBlox 而不使用 cuVSLAM，并采用其他 localization 与 mapping 方案，则可选相机范围更广，例如 Realsense。NvBlox 使用 cuVSLAM 提供的 pose 估计，但这些 pose 估计也可来自任意来源。它使用这些 pose 估计将传感器数据放置到场景中以填充环境模型。NvBlox 在单个立体相机上也能工作良好，但 cuVSLAM 通常需要两个或更多相机才能看到足够场景以获得稳健结果。

## 1. 初始设置

首先，我们需要使用 Docker 设置 [Isaac ROS Dev](https://nvidia-isaac-ros.github.io/getting_started/dev_env_setup.html) 环境，NVIDIA 强烈推荐这样做。

### 工具链设置

可在 Linux shell 中一次性运行以下命令块，或逐条执行：

```
sudo systemctl daemon-reload && sudo systemctl restart docker
sudo apt install git-lfs
git lfs install --skip-repo
mkdir -p  /mnt/nova_ssd/workspaces/isaac_ros-dev/src
echo "export ISAAC_ROS_WS=/mnt/nova_ssd/workspaces/isaac_ros-dev/" >> ~/.bashrc
source ~/.bashrc
```

这会设置 Git LFS（大文件存储），用于下载 Isaac ROS 源码仓库中存储的权重与文件。它还会创建开发者工作空间 `isaac_ros-dev`，可位于外接 SSD 或本地计算机上。建议使用外接 SSD 或 NVME 驱动器，以拥有足够存储运行本演示。

对于外接驱动器，使用 `echo "export ISAAC_ROS_WS=/mnt/nova_ssd/workspaces/isaac_ros-dev/" >> ~/.bashrc`

若无外接驱动器，或使用大容量（>1TB）内置驱动器，可将该行改为 `echo "export ISAAC_ROS_WS=/home/${USER}/workspaces/isaac_ros-dev/" >> ~/.bashrc`

这会设置环境变量 `ISAAC_ROS_WS`，用于将工作空间挂载到 Isaac ROS 容器，并用于其他 Isaac 工作流，因此始终设置该变量很重要。

> **注意**  
> NVIDIA Jetson Orin 与 Jetson Xavier 系列系统具有 M.2 Key-M（即 2280）插槽，支持板载 NVME SSD。NVIDIA SDKManager 安装工具提供将 Jetpack 镜像刷写到该驱动器的配置选项，以 PCIe 速度提供大容量存储，无需外接驱动器或 MicroSD 卡。

确保 mapping 用的 rosbag 与输出的 occupancy grid map 目录挂载到 docker 容器。可在 `${ISAAC_ROS_WS}/src/isaac_ros_common/scripts/.isaac_ros_dev-dockerargs` 中添加，然后重启容器：

```
echo -e '-v /mnt/nova_ssd/recordings:/mnt/nova_ssd/recordings' > ${ISAAC_ROS_WS}/src/isaac_ros_common/scripts/.isaac_ros_dev-dockerargs
echo -e '-v /mnt/nova_ssd/maps:/mnt/nova_ssd/maps' > ${ISAAC_ROS_WS}/src/isaac_ros_common/scripts/.isaac_ros_dev-dockerargs
```

接下来，克隆 `isaac_ros_common` 软件包，其中包含 Isaac ROS 的关键元素，包括 dockerfile 与在 Dev 环境中运行 Isaac 所需的脚本。

```
cd ${ISAAC_ROS_WS}/src && git clone -b release-3.2 https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_common.git
```

若使用 Nova Carter 设备，还需[执行以下步骤](https://nvidia-isaac-ros.github.io/robots/nova_carter/getting_started.html#repositories-setup-optional) 设置 docker 配置。

### 演示设置

现在可以启动容器：

```
cd ${ISAAC_ROS_WS}/src/isaac_ros_common && ./scripts/run_dev.sh
```

获得并设置 Isaac 后，可加入 `opennav_visual_navigation` 项目作为起点。

```
# Clones the project and creates a colcon_ws relative to your path
cd ${ISAAC_ROS_WS}/src && git clone git@github.com:open-navigation/opennav_visual_navigation.git
```

## 2. 软件与工作流概览

演示使用 Nova Carter 机器人，因此硬件通过 [nova_carter_bringup](https://github.com/NVIDIA-ISAAC-ROS/nova_carter/tree/main/nova_carter_bringup) 的 `navigation.launch.py` 与 `teleop.launch.py` 启动，这些 launch 文件会启动机器人硬件及演示所需的其他节点。它已预配置 Nav2、Isaac Perceptor，并与 Nova 参考平台高度集成。更多信息请参考该软件包。

要适配其他平台，请创建新的 `my_robot_nav` 软件包，其中：

- 启动机器人硬件 driver，用于接收命令、启动传感器、提供 transformation tree 等
- 启动 Isaac Perceptor，通常通过 `isaac_ros_perceptor_bringup` 软件包的 `perceptor_general.launch.py` 或 `perceptor_rgbd.launch.py`
- 以适当配置启动 Nav2（例如移除 AMCL 以使用 cuVSLAM，为 NvBlox 配置 Costmap）

使用这些 launch 文件替换本软件包中使用的 `nova_carter_bringup/launch/navigation.launch.py`。

演示配置为使用前方、左侧与右侧立体相机，在实时使用中通过 VSLAM 进行定位，并通过 NvBlox 进行 3D 重建。虽然后方相机也会提供有用信息（VSLAM mapping 数据集也会使用），但在当前 Isaac 版本下，它会增加超出 AGX Orin 实时处理能力的额外计算。未来版本或更新 Jetson 平台（如 Thor）可能改善这一点。2D 与 3D 激光雷达已禁用，本工作流中未使用。

## 3. 初始环境 Mapping

### 数据采集

第一步是生成数据集，以便在离线处理中创建 VSLAM map。在规模较大的空间中工作时，这无法在 Jetson 上实时完成，因此初始 mapping 会话需要遥控机器人，而非实时完成。

技巧与建议：

- 在开始移动机器人前，在起始 pose 停留 10 秒，以便未来用于 localization 测试
- 开始录制前先遥控机器人到开阔空间，确保未 docking 且相机未被墙、家具等遮挡，以保证起始数据包含可处理特征
- 对每个 5x5m 区域，大约驾驶 1 分钟
- 沿闭环行驶，并确保从多个角度采集数据（即沿不同方向行驶以获得不同视角）
- 不要长时间直线行驶，应绕行与蛇形移动
- 制作良好 VSLAM map 需要一定技巧，可能需要多次尝试

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/isaac_perceptor/assets/mapping1.gif" alt="mapping1.gif" width="800">

</p>

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/isaac_perceptor/assets/mapping2.gif" alt="mapping2.gif" width="800">

</p>

准备就绪后，在前述 docker 镜像内运行以下命令，并用 joystick 驱动机器人穿越空间：

```
ros2 launch isaac_ros_nova_recorder nova_recorder.launch.py \
    config:=nova-carter_hawk-4_imu \
    headless:=True
```

这会启动 `isaac_ros_nova_recorder` 节点（封装 `isaac_ros_data_recorder`），以及 `nova_carter_bringup` 软件包中的 teleop 节点。也可在主机环境中通过提供的便捷脚本启动录制：`./scripts/run_docker_nova_recorder.sh`

> **注意**  
> `config` 参数用于指定 mapping 期间使用的传感器集合。`nova-carter_hawk-4_imu` 配置仅使用 Nova Carter 机器人前方的 4 组立体相机，以及 onboard IMU。若没有 Hawk 相机或希望使用其他传感器，可查看 `/etc/nova` 下的其他 config。使用更多传感器会导致更大的 `rosbag2` 录制文件，并可能显著延长后处理时间。

可用 config 的更多细节见：

[https://nvidia-isaac-ros.github.io/v/release-3.1/repositories_and_packages/isaac_ros_nova/isaac_ros_data_recorder/index.html#try-more-examples](https://nvidia-isaac-ros.github.io/v/release-3.1/repositories_and_packages/isaac_ros_nova/isaac_ros_data_recorder/index.html#try-more-examples)

按照上述指南开始驱动机器人穿越空间。上例中 `nova_carter_recorder` 节点会开始录制 Nova Carter 机器人集成的 Hawk 相机立体图像。数据默认以 `rosbag2`（MCAP）文件形式存储在 `/mnt/nova_ssd/recordings` 目录。完整 nova_carter_recorder 教程见 [https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_nova/isaac_ros_nova_recorder/index.html](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_nova/isaac_ros_nova_recorder/index.html)，其中介绍其他命令行参数，例如将 mapping 运行存储到 Amazon S3 等。充分 mapping 区域后，记得做 loop closure，然后在启动录制的终端按 `CTRL-C`。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/isaac_perceptor/assets/loop_closures_demo.gif" alt="loop_closures_demo.gif" width="800">

</p>

mapping 空间的 loop closure 技巧。

完成后，你应能在 `/mnt/nova_ssd/recordings` 看到包含 MCAP 文件的目录，例如：

```
nvidia@carter-v24-nav2:/mnt/nova_ssd/recordings$ ls -l
total 5612708
drwxr-xr-x  2 root   root         4096 Sep 14 18:15 2025-09-15_01-07-21_rosbag2
drwxr-xr-x  2 root   root         4096 Sep 16 10:14 2025-09-16_17-13-45_rosbag2
drwxr-xr-x  2 root   root         4096 Sep 16 10:25 2025-09-16_17-14-57_rosbag2

[...]
```

请注意，即使短时间运行，录制文件也可能很大：

```
nvidia@carter-v24-nav2:/mnt/nova_ssd/recordings$ du -ah -d 1 2025-09-16_17-14-57_rosbag2
16K     2025-09-16_17-14-57_rosbag2/metadata.yaml
18G     2025-09-16_17-14-57_rosbag2/2025-09-16_17-14-57_rosbag2_0.mcap
18G     2025-09-16_17-14-57_rosbag2
nvidia@carter-v24-nav2:/mnt/nova_ssd/recordings$
```

### 数据处理

数据采集完成后，必须处理以生成用于 localization 的 cuVSLAM map，以及用于初始全局 localization 的 cuVGL map。可通过 `./tools/create_map.sh <PATH_TO_ROSBAG> <PATH_TO_OUTPUT_FOLDER>` 完成。例如使用推荐目录：

```
export LD_LIBRARY_PATH="/workspaces/isaac_ros-dev/ros_ws/isaac_ros_assets/models/dnn_stereo_disparity/dnn_stereo_disparity_v4.1.0_onnx/plugins/aarch64/:$LD_LIBRARY_PATH"

ros2 run isaac_mapping_ros create_map_offline.py --sensor_data_bag=/mnt/nova_ssd/recordings/<RECORDED_BAG_NAME> \
    --base_output_folder=/mnt/nova_ssd/recordings/maps \
    --print_mode all --steps_to_run edex,cuvslam,cuvgl
```

> **警告**  
> 从 `isaac-ros-ess` 4.1.0 版本开始，plugin 架构已更改以支持自定义 plugin。这意味着即使使用 NVIDIA 提供的默认 model，也需要显式提供已安装 model 的 plugin 路径。对于作为 `isaac-ros-ess-install-models` 软件包一部分安装的 `dnn_stereo_disparity` model，路径如下：
>
> `export LD_LIBRARY_PATH="/workspaces/isaac_ros-dev/ros_ws/isaac_ros_assets/models/dnn_stereo_disparity/dnn_stereo_disparity_v4.1.0_onnx/plugins/aarch64/:$LD_LIBRARY_PATH"`
>
> 未设置该变量会导致 depth 与 occupancy_map 生成步骤失败。

完成后，你应看到类似以下输出：

```
nvidia@carter-v24-nav2:/mnt/nova_ssd/recordings/maps$ ls -l 2025-11-13_04-02-21_2025-11-13_02-54-48_rosbag2/
total 68
drwxr-xr-x  5 nvidia nvidia  4096 Nov 13 16:55 cuvgl_map
drwxr-xr-x  2 nvidia nvidia  4096 Nov 12 23:11 cuvslam_map
drwxr-xr-x 10 nvidia nvidia  4096 Nov 12 23:16 edex
drwxr-xr-x  2 nvidia nvidia  4096 Nov 13 00:40 logs
drwxr-xr-x  2 nvidia nvidia  4096 Nov 12 23:12 poses
nvidia@carter-v24-nav2:/mnt/nova_ssd/recordings/maps$
```

该步骤可能需要一些时间（取决于录制长度，最长可达数小时），并会使用 Jetson 的全部算力。建议处理期间不要在 Jetson 上运行其他负载。

### 最终结果

所有脚本运行完成后，最终目录内容应类似如下：

```
nvidia@carter-v24-nav2:/mnt/nova_ssd/recordings/maps$ ls -l 2025-11-13_04-02-21_2025-11-13_02-54-48_rosbag2/
total 68
drwxr-xr-x  5 nvidia nvidia  4096 Nov 13 16:55 cuvgl_map
drwxr-xr-x  2 nvidia nvidia  4096 Nov 12 23:11 cuvslam_map
drwxr-xr-x 10 nvidia nvidia  4096 Nov 12 23:16 edex
drwxr-xr-x  2 nvidia nvidia  4096 Nov 26 00:40 logs
drwxr-xr-x  4 nvidia nvidia  4096 Nov 12 23:21 map_frames
-rw-r--r--  1 nvidia nvidia    93 Nov 26 00:40 metadata.yaml
-rw-r--r--  1 root   root   17267 Nov 26 01:07 occupancy_map.png
-rw-r--r--  1 root   root     134 Nov 26 01:07 occupancy_map.yaml
drwxr-xr-x  2 nvidia nvidia  4096 Nov 12 23:12 poses
nvidia@carter-v24-nav2:/mnt/nova_ssd/recordings/maps$
```

说明：

- `cuvgl_map` - 包含与 `cuvslam_map` 配合使用的 Visual Global Localization 数据库，包括 Visual Bag Of Words（VBOW）数据等
- `cuvslam_map` - 包含 VSLAM map
- `edex` - 相机内参与 frame 元数据
- `depth` - 由 isaac_ros_dnn_stereo_disparity DNN model 与 ESS plugin 生成的 depth map
- `map_frames` - 按相机拆分的录制 camera topic 数据，包括 raw 与 depth 图像
- `poses` - pose 数据库

除已填充的 map 目录外，还有 `occupancy_map.png` 与 `occupancy_map.yaml` 文件。它们对 point-to-point VSLAM navigation 很有用。YAML 文件应引用 PNG 文件，并看起来像典型的 2D ROS map 元数据文件：

```
image: "occupancy_map.png"
mode: "trinary"
resolution: 0.05
origin: [-20.8, -16, 0]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.25
```

让我们看一下 `occupancy_map.png` 本身：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/isaac_perceptor/assets/occupancy_map.png" alt="occupancy_map.png" width="800">

</p>

我们会注意到，它缺少 LIDAR 生成的 occupancy grid map 中常见的精细细节。这是图像数据转换为 depth 数据的产物，也凸显了录制 visual 数据时使用上述 loop-closure 技巧的重要性。尽管外观如此，该 map 对空间中的 visual navigation 已足够。occupancy map 只是 robot 在 visual navigation 期间使用的整个 localization 栈中的一层。Isaac ROS Perceptor 还会使用 cuvslam_map、cuvgl_map 以及机器人相机 live 图像数据，在已 map 空间中对特征进行定位。

## 4. 导航测试

初始设置完成后，即可开始使用 visual localization 与 collision avoidance 进行导航！

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/isaac_perceptor/assets/isaac_ros_perceptor_polymath_zoomed_out.png" alt="isaac_ros_perceptor_polymath_zoomed_out.png" width="800">

</p>

只需运行主演示 launch 文件即可看到效果！

```
ros2 launch opennav_visual_nav_demo visual_nav_demo_launch.py
```

> **注意**  
> 该命令封装了更完整的命令：
>
> `ros2 launch nova_carter_bringup perceptor.launch.py use_foxglove_whitelist:=false stereo_camera_configuration:=front_left_right_configuration disable_vgl:=False vslam_load_map_folder_path:=$vslam_dir vgl_map_dir:=$vgl_dir occupancy_map_yaml_file:=$occupancy_map_path vslam_enable_slam:=True`
>
> 运行此命令时，用户需要从单独终端 attach 到容器并运行：
>
> `ros2 launch nav2_bringup navigation_launch.py`
>
> 以启动 Nav2。NVIDIA 提供自己的 VSLAM 栈，因此默认不启动 Nav2。

你现在应在 Foxglove Studio 中看到类似如下内容：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/isaac_perceptor/assets/isaac_ros_perceptor_nvblox_kitchen.png" alt="isaac_ros_perceptor_nvblox_kitchen.png" width="800">

</p>

现在可以像下方视频一样进行导航！特别感谢 Nav2 赞助方 [Polymath Robotics](https://www.polymathrobotics.com/) 允许我们在假期使用其空间进行演示。

[▶ 观看视频](https://www.youtube.com/watch?v=axvemCE_lLE)

## 5. 结论与扩展

本教程展示了 Nav2 如何在不使用 lidar 或 depth 相机的情况下，借助 NVIDIA 技术（Jetson、Isaac ROS、Isaac Perceptor、Nova 参考平台）实现纯视觉导航。要在 Visual Navigation 中进一步利用视觉能力，还可使用 Isaac SDK、ZED SDK 或其他 AI 技术，借助 GPU 实现：

- 目标检测或 semantic segmentation：`isaac-ros-peoplenet` 与 `isaac-ros-peoplesemsegnet`，用于人员识别以及从 map 空间中分割人员
- Ground 或 freespace segmentation
- 探索其他 VSLAM、VIO 或 3D Mapping 技术

### 资源

更多详细信息见以下文档：

- [Isaac ROS Visual SLAM](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_visual_slam/isaac_ros_visual_slam/index.html)
- [Isaac ROS NvBlox](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_nvblox/index.html)
- [Isaac ROS Visual Global Localization](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_mapping_and_localization/isaac_ros_visual_global_localization/index.html)
- [Disparity Mapping & Image Fusion with Isaac ROS DNN ESS](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_dnn_stereo_depth/index.html)
- [Isaac ROS Stereo Image Proc](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_image_pipeline/isaac_ros_stereo_image_proc/index.html)
- [Isaac Perceptor Docs](https://nvidia-isaac-ros.github.io/reference_workflows/isaac_perceptor/index.html)
- [Isaac ROS Mapping](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_mapping_and_localization/isaac_mapping_ros/index.html)
- [Nvidia TensorRT - CUDA Accelerated TensorFlow](https://developer.nvidia.com/tensorrt)

相关 GitHub 仓库：

- [https://github.com/NVIDIA-ISAAC-ROS/nova_carter](https://github.com/NVIDIA-ISAAC-ROS/nova_carter)
- [https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_mapping_and_localization](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_mapping_and_localization)
- [https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam/tree/main](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam/tree/main)
- [https://github.com/NVIDIA-ISAAC-ROS/isaac_perceptor/tree/main/isaac_ros_perceptor_bringup](https://github.com/NVIDIA-ISAAC-ROS/isaac_perceptor/tree/main/isaac_ros_perceptor_bringup)
- [https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nova](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nova)
- [https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nvblox](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nvblox)

更多演示：

- [Tutorial: Mapping and Localization with Isaac Perceptor](https://nvidia-isaac-ros.github.io/reference_workflows/isaac_perceptor/tutorial_mapping_and_localization.html)
- [Tutorial: Camera-based 3D Perception with Isaac Perceptor on the Nova Carter](https://nvidia-isaac-ros.github.io/reference_workflows/isaac_perceptor/tutorials_on_carter/demo_perceptor.html)
- [Tutorial: Autonomous Navigation with Isaac Perceptor and Nav2 on the Nova Carter](https://nvidia-isaac-ros.github.io/reference_workflows/isaac_perceptor/tutorials_on_carter/demo_navigation.html)

### Troubleshooting

#### Isaac Perceptor API Usage Errors

`Error Code 6: API Usage Error (The engine plan file is not compatible with this version of TensorRT, expecting library version 10.7.0.23 got...`

当 Nova Carter 主机安装的软件包与 Docker 容器内安装的软件包不一致，尤其是 TensorRT 与 nvblox 软件包时，会出现此错误。更具体地说，这通常是因为 Nova Carter JetPack 安装提供 TensorRT（tensorrt、nvinfer 等）10.3.x 版本，而开发 Docker 容器使用 10.7.x 版本。

见 [在 Nova Carter 上为 Isaac Perceptor 重建 TensorRT Engine](isaac_perceptor/01_rebuilding_tensorrt_engine.md) 获取逐步修复指南。

`Error Code 4: API Usage Error`

作为 `Error Code 6:` 问题的 engine 重新生成方案的一部分，通常应避免此错误。若仍出现，问题与 trtexec 生成的新 .engine 与 .plan 文件有关。默认情况下 trtexec 会生成 “lean” .engine runtime model。`dnn_stereo_disparity` 节点成功运行需要 “full” runtime model。

#### Library Path Errors

`ess_engine_x.so: No such file or directory`

这是 Docker 容器上的 Library path 问题，`isaac_ros_mapping` 可能抛出该错误。在 Docker startup/entrypoint 脚本中，将 LD_LIBRARY 设置为包含 `$ISAAC_ROS_WS/isaac_ros_assets` 路径作为 LD_LIBRARY_PATH 的一部分，或在处理 `isaac_nova_recorder` 录制的数据时将其 prepend 到 launch 脚本。一行修复示例：

```
LD_LIBRARY_PATH="/workspaces/isaac_ros-dev/ros_ws/isaac_ros_assets/models/dnn_stereo_disparity/dnn_stereo_disparity_v4.1.0_onnx/plugins/aarch64/:$LD_LIBRARY_PATH" \
ros2 run isaac_mapping_ros create_map_offline.py \
--sensor_data_bag=/mnt/nova_ssd/recordings/<PATH_TO_RECORDED_DATA>/ \
--base_output_folder=/mnt/nova_ssd/recordings/maps/
```

这也可能影响 depth 与 occupancy map 生成，导致 isaac_ros_dnn_disparity 相关错误。

#### Troubleshooting map generation

默认情况下，`./tools/create_map.sh` 脚本可能因多种原因无法生成 map 的所有阶段。若反复崩溃，一种 workaround 是分步生成 VSLAM 所需的 map 数据。

例如，若在生成 depth 与 occupancy_map 数据时遇到错误，可跳过这些步骤，仅生成 cuvgl 与 cuvslam 资源：

```
ros2 run isaac_mapping_ros create_map_offline.py --sensor_data_bag=/mnt/nova_ssd/recordings/<path_to_recorded_bag_file>/ \
--steps_to_run edex cuvslam map_frames cuvgl
```

若希望使用现有数据继续处理并（重新）生成 cuvslam 数据集，可运行：

```
ros2 run isaac_mapping_ros create_map_offline.py --sensor_data_bag=/mnt/nova_ssd/recordings/<path_to_recorded_bag_file>/ \
--map_dir=/mnt/nova_ssd/recordings/maps/${EXISTING_MAP_DIR}/ --steps_to_run cuvslam
```

类似地，单独运行 depth 步骤的命令为：

```
export LD_LIBRARY_PATH="${ISAAC_ROS_WS}/isaac_ros_assets/models/dnn_stereo_disparity/dnn_stereo_disparity_v4.1.0_onnx/plugins/aarch64:$LD_LIBRARY_PATH"

ros2 run isaac_mapping_ros run_ess_ros_offline.py \
 --image_dir=/mnt/nova_ssd/recordings/maps/${EXISTING_MAP_DIR}/map_frames/raw \
 --output_dir=/mnt/nova_ssd/recordings/maps/${EXISTING_MAP_DIR}/map_frames/depth \
--frames_meta_file=/mnt/nova_ssd/recordings/maps/${EXISTING_MAP_DIR}/map_frames/raw/frames_meta.json
```

occupancy_map 生成步骤可使用以下命令：

```
ros2 run isaac_mapping_ros create_map_offline.py \
--sensor_data_bag=/mnt/nova_ssd/recordings/${BAG_DIR} \
--base_output_folder=/mnt/nova_ssd/recordings/maps \
--map_dir=/mnt/nova_ssd/recordings/maps/${EXISTING_MAP_DIR} \
--print_mode all --steps_to_run occupancy
```

`./tools/create_map.sh` 使用的大多数工具可在 Docker 容器的 `/opt/ros/humble/lib/isaac_mapping_ros` 下找到，必要时可单独运行：

```
root@carter-v24-nav2:/opt/ros/humble/lib/isaac_mapping_ros# ls -l
total 7080
-rwxr-xr-x 1 root root  100512 Jul 10 00:17 camera_frame_selection
-rwxr-xr-x 1 root root  112816 Jul 10 00:17 copy_image_dir_main
-rwxr-xr-x 1 root root    7099 Jul 10 00:15 create_cuvgl_map.py
-rwxr-xr-x 1 root root   17072 Jul 10 00:15 create_map_offline.py
-rwxr-xr-x 1 root root  116912 Jul 10 00:17 decode_video
-rwxr-xr-x 1 root root  121016 Jul 10 00:17 mapping_pose_to_rosbag
-rwxr-xr-x 1 root root 5233656 Jul 10 00:17 optimize_vo_with_keyframe_pose_main
-rwxr-xr-x 1 root root   67680 Jul 10 00:17 rosbag_poses_to_tum_format
-rwxr-xr-x 1 root root 1129064 Jul 10 00:17 rosbag_to_mapping_data
-rwxr-xr-x 1 root root   18543 Jul 10 00:15 run_ess_ros_offline.py
-rwxr-xr-x 1 root root   43304 Jul 10 00:17 run_nvblox
-rwxr-xr-x 1 root root    4001 Jul 10 00:15 run_rosbag_to_mapping_data.py
-rwxr-xr-x 1 root root  112856 Jul 10 00:17 select_frames_meta
-rwxr-xr-x 1 root root  141512 Jul 10 00:17 update_keyframe_pose_main
root@carter-v24-nav2:/opt/ros/humble/lib/isaac_mapping_ros#
```

这些内容在 NVIDIA 教程 [https://nvidia-isaac-ros.github.io/reference_workflows/isaac_perceptor/tutorial_mapping_and_localization.html#creating-maps](https://nvidia-isaac-ros.github.io/reference_workflows/isaac_perceptor/tutorial_mapping_and_localization.html#creating-maps) 中有详细说明。
