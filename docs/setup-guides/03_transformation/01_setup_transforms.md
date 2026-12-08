# 配置坐标变换（Setting Up Transformations）

> 原文：[Setting Up Transformations](https://docs.nav2.org/setup_guides/transformation/setup_transforms.html)  
> 所属：[First-Time Robot Setup Guide](../index.md)

本指南介绍 Nav2 所需的各类坐标变换（transform）。这些变换使 Nav2 能够将来自传感器、里程计等不同来源的信息转换到相应坐标系中使用。下图展示了一台机器人完整的 TF 树；不过我们会从更简单的情形入手。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/transformation/assets/tf_full_tree.png" alt="tf_full_tree.png" width="800">

</p>

本教程首先简要介绍 ROS 中的坐标变换；其次通过 TF2 静态发布器的命令行演示直观感受其工作方式；最后说明 Nav2 正常运行所必须发布的变换。

## 坐标变换简介（Transforms Introduction）

> **注意**  
> 本节内容改编自 ROS (1) Navigation 文档中的 [Setting Up You Robot using tf](http://wiki.ros.org/navigation/Tutorials/RobotSetup/TF) 教程。

许多 ROS 包要求使用 TF2 包发布机器人的变换树（transform tree）。变换树定义了不同坐标系之间的关系，包括平移、旋转以及相对运动。为便于理解，我们以一个简单机器人为例：移动底盘上安装了一个激光传感器。

该机器人定义了两个坐标系：一个对应移动底盘的中心点，另一个对应安装在底盘顶部的激光传感器中心点。我们将附着在移动底盘上的坐标系称为 `base_link`，将附着在激光上的坐标系称为 `base_laser`。下一节将更详细地讨论这些坐标系的命名与约定。

此时，假设我们已有来自激光的数据，即激光中心点到各方向的距离测量值。换言之，我们拥有 `base_laser` 坐标系下的数据。

现在，假设我们希望利用这些数据帮助移动底盘避开环境中的障碍物。要做到这一点，我们需要一种方法，将接收到的激光扫描从 `base_laser` 坐标系变换到 `base_link` 坐标系。本质上，我们需要定义 `base_laser` 与 `base_link` 两个坐标系之间的关系。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/transformation/assets/simple_robot.png" alt="simple_robot.png" width="800">

</p>

在定义这一关系时，假设我们仅有的信息是：激光传感器安装在移动底盘中心点前方 10 cm、上方 20 cm 处。这就给出了 `base_link` 与 `base_laser` 之间的平移偏移。具体而言，要将数据从 `base_link` 变换到 `base_laser`，需施加平移 (x: 0.1m, y: 0.0m, z: 0.2m)；反之，从 `base_laser` 到 `base_link` 则需施加相反的平移 (x: -0.1m, y: 0.0m, z: -0.20m)。

我们可以选择自行管理这种关系——即在需要时存储并应用坐标系之间的平移——但随着坐标系数量增加，这会非常繁琐。幸运的是，我们不必自己做这些工作。我们只需用 TF2 定义一次 `base_link` 与 `base_laser` 的关系，由它负责两者之间的变换。这在处理非静态变换时尤其有用，例如一组彼此相对运动的坐标系，如地图坐标系中的机器人底盘坐标系。

要使用 TF2 定义并存储 `base_link` 与 `base_laser` 的关系，需要将它们加入变换树。概念上，变换树中的每个节点对应一个坐标系，每条边对应从当前节点到其子节点所需施加的变换。TF2 使用树结构来保证任意两个坐标系之间只有唯一一条遍历路径，并假定树中所有边均从父节点指向子节点。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/transformation/assets/tf_robot.png" alt="tf_robot.png" width="800">

</p>

要为这个简单示例创建变换树，我们创建两个节点：一个对应 `base_link` 坐标系，一个对应 `base_laser` 坐标系。要在两者之间建立边，首先需要决定哪个节点为父、哪个为子。请记住——这一区分很重要，因为 TF2 假定所有变换均从父节点流向子节点。

我们选择 `base_link` 作为父坐标系，因为当向机器人添加其他部件/传感器时，通过 `base_link` 再到达 `base_laser` 最为合理。这意味着连接 `base_link` 与 `base_laser` 的边的变换为 (x: 0.1m, y: 0.0m, z: 0.2m)。

建立此变换树后，将 `base_laser` 坐标系中接收到的激光扫描转换到 `base_link` 坐标系，只需调用 TF2 库即可。机器人现在可以在 `base_link` 坐标系中利用激光扫描信息，安全地规划避开环境中的障碍物。

## 静态变换发布器演示（Static Transform Publisher Demo）

> **警告**  
> 若你刚接触 ROS 2，或尚未配置好开发环境，请先参考官方 [ROS 2 Installation Documentation](https://docs.ros.org/en/rolling/Installation.html) 中的资源，正确配置你的系统。

下面尝试用 TF2 提供的 `static_transform_publisher` 工具发布一个非常简单的变换。我们将发布从 `base_link` 到 `base_laser` 的变换，平移量为 (x: 0.1m, y: 0.0m, z: 0.2m)。注意，该变换与本文前面示意图中的定义一致。

打开命令行并执行以下命令：

```
ros2 run tf2_ros static_transform_publisher --x 0.1 --y 0 --z 0.2 --roll 0 --pitch 0 --yaw 0 --frame-id base_link --child-frame-id base_laser
```

这样，我们已成功在 TF2 中发布 `base_link` 到 `base_laser` 的变换。接下来通过 `tf2_echo` 检查是否正常工作。另开一个命令行窗口并执行：

```
ros2 run tf2_ros tf2_echo base_link base_laser
```

你应能看到类似下面的重复输出：

```
At time 0.0
- Translation: [0.100, 0.000, 0.200]
- Rotation: in Quaternion [0.000, 0.000, 0.000, 1.000]
```

以上就是这个简短演示的全部内容——我们已成功使用 TF2 库发布从 `base_link` 到 `base_laser` 的变换。注意，我们不建议在真实机器人项目中用上述方式发布变换，它只是为了快速演示 TF2 的工作方式。对于真实机器人系统，应创建 URDF 文件，将此类信息以及更多机器人描述嵌入其中，供 `robot_state_publisher` 使用，而不是 `static_transform_publisher`。更实用、更合适的方法将在 [配置 URDF](../04_urdf/01_setup_urdf.md) 教程中讨论。

> **参见**  
> 若想进一步了解 TF2 以及如何创建自定义变换发布器，请参阅官方 [TF2 Documentation](https://wiki.ros.org/tf2/Tutorials)。

## Navigation2 中的坐标变换（Transforms in Navigation2）

有两份重要的 ROS REP 文档强烈建议你阅读。这些文档详述了 ROS 社区制定的标准，以确保不同包之间的正确协作。Nav2 同样遵循这些标准与约定。

- [REP 105 - Coordinate Frames for Mobile Platforms](https://www.ros.org/reps/rep-0105.html)
- [REP 103 - Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)

简要概括 REP 105：该文档规定了 ROS 中不同坐标系的命名约定及语义含义。与本教程相关的是 `base_link`、`odom` 和 `map` 坐标系。`base_link` 是附着在机器人固定位置（通常是主底盘及其旋转中心）的坐标系。`odom` 坐标系相对于机器人起始位置固定，主要用于局部一致的距离表示。`map` 坐标系则是世界固定坐标系，用于全局一致的距离表示。

REP 103 则讨论标准度量单位及其他相关约定，以尽量减少不同 ROS 包之间的集成问题。基本要点是：坐标系按右手定则定义，Z 轴向上、X 轴向前，单位应使用标准 SI 单位。

下面进入 Navigation2 包正确运行所需的具体内容。Nav2 要求在 ROS 中发布以下变换：

- `map` => `odom`
- `odom` => `base_link`
- `base_link` => `base_laser`（传感器基坐标系）

> **注意**  
> `base_laser` 坐标系未包含在 REP 105 标准中。本指南用该名称指代机器人平台上激光传感器的坐标系。若存在多个传感器基坐标系（例如 `camera_link`、`base_laser2`、`lidar_link` 等），则每个都需要发布回到 `base_link` 的变换。

第一个变换 `map` => `odom` 通常由处理定位与建图的其他 ROS 包（如 AMCL）提供。该变换在使用中实时更新，因此不在机器人 TF 树中设置静态值。关于如何配置的详细说明可能相当复杂，强烈建议查阅你所用平台对应的建图或定位包文档。所有符合 ROS 规范的 SLAM 与定位包在启动时都会自动提供该变换。

`odom` => `base_link` 通常由里程计系统通过轮式编码器等传感器发布，一般借助 IMU、轮式编码器、VIO 等里程计传感器的融合，使用 `robot_localization` 包计算。

其余静态定义的变换（例如 `base_link` => `base_laser`、`base_link` => `wheels`、`wheels` => `IMU` 等）是本指南后续讨论的重点。Nav2 利用该变换树，将传感器或其他关注坐标系的信息正确关联到机器人的其余部分。这些坐标系之间的变换通常通过 Robot State Publisher 与通用机器人描述文件（URDF）提供给 Nav2。若平台上还有更多传感器坐标系，则需要发布从 `base_link` 到每个传感器坐标系的变换树。

> **参见**  
> 关于坐标变换的用法及其如何用于估计机器人当前状态的更深入讨论，强烈建议阅读 [Navigation Concepts](../../concepts/index.md) 中的状态估计（State Estimation）主题。

## 小结（Conclusion）

本教程讨论了坐标变换的概念及其在 Nav2 中的用法。

在最后一部分，我们还探索了使用 TF2 的 `static_transform_publisher` 发布变换。你可以用这种方式为 Nav2 配置变换，但通常并非最佳做法。在大多数机器人项目中，我们使用 Robot State Publisher，因为它更易用，且随机器人复杂度增加仍能良好扩展。下一篇 [配置 URDF](../04_urdf/01_setup_urdf.md) 教程将介绍 Robot State Publisher、URDF 及其配置方法。

最后，我们还讨论了 Nav2 要求发布的三类变换，以及配置时需要留意的 REP 文档。
