# 使用 VIO 增强机器人里程计

> 原文：[Using VIO to Augment Robot Odometry](https://docs.nav2.org/tutorials/docs/integrating_vio.html)  
> 所属：[General Tutorials](../index.md)

- [概述](#overview)
- [设置 ZED X 相机](#setting-up-the-zed-x-camera)
- [设置 ZED ROS](#setting-up-zed-ros)
- [将 VIO 融合到局部状态估计](#fusing-vio-into-local-state-estimate)
- [将 VSLAM 融合到全局状态估计](#fusing-vslam-into-global-state-estimate)

## 概述 {#overview}

本教程介绍如何在基于 Nav2 和 ROS 2 的机器人系统中设置视觉-惯性里程计（Visual-Inertial Odometry，VIO），以增强机器人里程计。

许多现代机器人平台在高质量轮式里程计方面配置不理想。例如，差速、履带、使用麦克纳姆轮的全向以及腿式机器人，以产生次优里程计而著称。这类平台在机器人领域越来越常见，需要增强或替代里程计来源。此外，一些机器人技术应用涉及改造现有设备，这些设备可能根本没有里程计。

计算机视觉和机器人学的一个子领域研究如何使用视觉（如相机）和惯性（如 IMU）数据来计算独立于机器人机械结构的高速相对运动。这对缺乏准确内在里程计传感能力的 UAV，或内在里程计测量较差的移动机器人尤其有用。

因此，本教程逐步讲解将 VIO 集成到机器人系统中，以替代或增强轮式里程计，使机器人能够自主导航，并获得良好工程系统所需的优质状态估计，从而准确、可预测地完成任务。

本教程全程使用 [Stereolabs](https://www.stereolabs.com) SDK 的 [Position Tracking](https://www.stereolabs.com/docs/positional-tracking/) 功能作为 VIO 方案，配合新的 [ZED X](https://www.stereolabs.com/zed-x/) 相机。该 VIO 方案易于使用，配合 ZED 相机模块可免费获得生产级性能。

[▶ 观看视频](https://cdn2.stereolabs.com/docs/positional-tracking/images/zed-positional-tracking.mp4)

> **注意**
>
> 虽然本教程使用 Stereolabs SDK 和 ZED X 相机，但也可 broadly 用于其他方案。不过，我们推荐此选项，因为它与相机硬件和 Jetson 计算架构紧密耦合，性能高且开箱即用。Open Navigation 的经验是，测试开源 VIO 方案并尝试修复立体相机 ROS 驱动的时间同步问题，可能需要数月才能达到实用质量。而这是一个非常便捷的一站式集成方案。

## 设置 ZED X 相机 {#setting-up-the-zed-x-camera}

本教程选用 ZED X，原因包括：

- 尺寸较小，与其他 AMR 深度传感器类似
- 在移动机器人和操作相关距离内提供高质量深度信息
- 硬件同步 IMU
- 广角视场，多数情况下只需一个相机
- 使用 GMSL2 连接器而非 USB（好！）
- 全局快门相机，提升质量并减少运动模糊

不过，任何带 IMU 的其他 ZED 相机也可使用（ZED2、ZED2i、ZED mini 等）。若使用 ZED X，可查看 [YouTube 播放列表](https://www.youtube.com/watch?v=sEH07WwB8X0&list=PLekRVIRfsmj-P74wmB5qXLYujbelQsW5O)，逐步演示如何为 ROS 2 设置 Nvidia Jetson 和 ZED X；或查看 [ZED X Getting Started 页面](https://www.stereolabs.com/docs/get-started-with-zed-x/)，安装继续所需的 SDK、ZED X 驱动和 ROS 2 驱动。

此时，应能运行以下命令之一启动驱动并在 Rviz 中可视化传感器数据。注意这些是 ROS 2 component 节点，也可加载到系统的 component manager 中以 minimize 序列化带来的延迟。

```
$ ros2 launch zed_wrapper zedx.launch.py
$ ros2 launch zed_wrapper zedxm.launch.py

```

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/integrating_vio/assets/vio.png" alt="vio.png" width="800">

截至 2023 年 9 月，驱动开箱即用会自行产生完整的 `map->odom->base_link->camera` 树。这是因为 Pose SDK 不仅能产生 VIO，还能产生带 loop-closure 的 VSLAM，表示完整状态估计 TF 树。

我们希望将外部 IMU、轮式里程计、GPS 或其他传感器融合到局部或全局状态估计中，因此需要禁用 `map->odom` 和 `odom->base_link` 的 TF 发布，改由融合输出提供。尤其考虑到 ZED X 相机对 `base_link` 帧的性质一无所知。不过，若希望将 ZED 的状态估计用于整个系统而无需进一步传感器融合，完全可以！

## 设置 ZED ROS {#setting-up-zed-ros}

要单独运行 VIO，需要：

- 停止计算 VSLAM 的 `map->odom` TF 变换。TF 树的这部分由全局定位方案提供（如 AMCL、GPS、融合全局状态估计）。
- 禁用 VIO 发布 `odom->camera`，改为发布 VIO 位姿解算的 `nav_msgs/Odometry` 供融合。默认 `zed_wrapper` 在 `odom` 话题下发布，但建议 remap 到非保留话题名（例如 `camera_odom`）。
- 重新配置 ZED Wrapper 参数以获得最佳 VIO。
- `two_d_mode` 将强制位姿跟踪为 2D 维度（如 X、Y、Yaw），适用于室内或 2D 应用。
- `pos_tracking_enabled` 将启用或禁用位姿跟踪（此处我们需要它！）。
- `path_max_count` 将设置随时间位姿可视化的最大大小。默认无限，应设为有限值。
- `qos_depth` 将设置整个驱动的 QoS 深度。所有选项设为 3-5。设为 1 可能在 compute 极短暂波动时丢消息。3-5 允许缓冲少量测量以处理极短波动，但在 CPU  thrashing 时仍会清除。

因此，对 `zed_wrapper` 默认参数做如下更新：

```
pos_tracking:
    publish_tf: false # Disables odom -> base_link TF transformation
    publish_map_tf: true # Disables map -> odom TF transformation
    area_memory: false # Disables loop closure computation, but Pose topic for global VSLAM still published (but now pure VIO)

    # Optional optimizations
    two_d_mode: false # Or true, up to you!
    pos_tracking_enabled: true # of course!
    path_max_count: 30
    qos_depth: 5

```

可选地，将 zed `odom` 话题 remap 到其他系统未保留或不常用的话题。在 ZED launch 文件的 node / launch 文件中添加：

```
remappings=[('odom', 'camera_odom')]

```

> **注意**
>
> ZED 驱动会发布两个位姿跟踪话题：`pose` 和 `odom`。Pose 是带 loop closure 的完整 V-SLAM 位姿（若 `area_memory: false` 则无）。odom 话题包含我们需要的实际 VIO，以帧捕获速率发布。Pose 话题可能以不规则频率发布，取决于 loop-closure。因此，局部融合应使用 `odom`。

## 将 VIO 融合到局部状态估计 {#fusing-vio-into-local-state-estimate}

ZED ROS 2 驱动已配置为将 VIO 发布到话题，并将 TF 树留给融合算法和 Robot State Publisher（如 URDF），现在可以使用 `robot_localization` 包将 VIO 融合到 broader 状态估计中。

该包是通用 EKF 和 UKF 状态估计方案，可处理多种不同话题、不同速率和不同类型的输入。若不熟悉 `robot_localization`，请参阅 [First-Time Robot Setup Guide](../../setup-guides/index.md) 的 Odometry 页面获取基本信息，以及[该包的详细文档](http://docs.ros.org/en/noetic/api/robot_localization/html/index.html)。

大多数用户此时已有 `robot_localization` 配置文件，用于融合现有传感器（如轮式里程计（即使较差）和机器人 IMU）。我们将在配置中添加新的 odom 字段 `odom1`，将 VIO 的位置和朝向融合到滤波器中。若这是第一个 odom 字段，使用 `odom0`，并可在 [ekf.yaml](https://github.com/cra-ros-pkg/robot_localization/blob/ros2/params/ekf.yaml) 基础上创建文件。

```
odom1: camera_odom # Adjust if namespacing ZED camera (e.g. /zed/odom)
odom1_config: [true,  true,  true,  # X, Y, Z
               true,  true,  true,  # Roll, Pitch, Yaw
               false, false, false, # Vx, Vy, Vz
               false, false, false,  # Vroll, Vpitch, Vyaw
               false, false, false] # Ax, Ay, Az
odom1_differential: false
odom1_relative: true
odom1_queue_size: 2

```

> **注意**
>
> 我们融合 Roll、Pitch 和 Yaw。若 EKF 或 ZED 在 2D 模式下运行，则将 Roll 和 Pitch 字段设为 `false`。若认为 VIO 可能出现跳变，可考虑使用 `odom1_pose_rejection_threshold` 设置阈值，在相对最近更新足够离谱时拒绝更新。此时，将 differential 设为 true 也有帮助，避免单次错误更新移动整个坐标系。

请确保 EKF 的 `frequency`、`two_d_mode`、`publish_tf` 和关键帧适合你的应用。在仅平坦室内环境导航时，通常希望发布 TF 并开启 2D 模式。

### 将 VSLAM 融合到全局状态估计 {#fusing-vslam-into-global-state-estimate}

虽超出本教程范围，但可继续产生带 loop closure 的 VSLAM 结果用于全局定位（一般情况以及使用 Stereolabs Position Tracking SDK）。集成步骤与前面章节类似，除了：

- 继续禁用 `map->odom` 的 TF 树，但全局位姿话题仍会在 `pose` 下发布供融合
- 将该话题融合到 `world_frame: map` 的全局定位 EKF 中，与其他信息源（如外部 IMU、AMCL、GPS 等）一起
- 多种全局定位技术的融合应谨慎进行。最可信的来源应设 `_differential: false` 以使用实际位姿信息。所有其他后续系统应使用 `_differential: true`，避免 diverging 坐标系产生 bouncing 解。这样会将一个作为绝对位姿融合，另一个作为迭代间位姿变化融合。

## 测试效果！ {#testing-it-out}

下方示例中，我们将 Stereolabs SDK 的 Pose Tracking VIO 方案与机器人的外部 IMU 和里程计融合（如 `robot_localization` 有 `odom0`、`odom1` 和 `imu0`），以改善户外腿式机器人平台的导航性能。机器人基于腿部运动的内部里程计相当差，导致自主导航性能普遍不佳。

这些数据集上视觉-惯性里程计的误差为 70 米路径的 4.1%。对于轮式编码器 + IMU 的「良好」里程计，我希望看到 fully tuned 后 2-3%（或「优秀」里程计低于 1%），因此这是很好的来源！与腿式机器人里程计融合后，整体性能提升到可接受水平！

> **注意**
>
> Steve 正用操纵杆带着机器狗穿过旧金山金门公园收集这些数据。Steve 是个糟糕的机器人驾驶员（他不玩电子游戏），你看到的之字形是由于他操纵杆控制不佳 + 四足机器人上有大量不对称额外重量。这不代表 Nav2，应该被 mock。这是为了在更 harsh 条件下测试 VIO 精度……嗯……就这么说吧。

[▶ 观看视频](https://www.youtube.com/watch?v=VWfzeZJdtpc&t=143)

[▶ 观看视频](https://www.youtube.com/watch?v=Flf6fyeyzIw)
