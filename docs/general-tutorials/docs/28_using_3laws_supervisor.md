# 使用 3Laws Supervisor 增强 Nav2 安全性

> 原文：[Enhanced Safety for Nav2 using 3Laws Supervisor](https://docs.nav2.org/tutorials/docs/using_3laws_supervisor.html)  
> 所属：[General Tutorials](../index.md)

[▶ 观看视频](https://www.youtube.com/watch?v=KDMI70BuDs0)

本教程介绍如何将 [3Laws Robotics](https://3laws.io/) Supervisor 与 Nav2 栈集成，以增强导航任务期间的安全性。3Laws Supervisor 是一种动态避碰解决方案，可为注重安全的生产环境增强 Nav2。它提供一个层，监控机器人的行为和传感器，实时调整机器人的期望轨迹，以更好地避免碰撞和其他危险。与许多安全或碰撞监控系统（即 `nav2_collision_monitor` 或安全级激光雷达区域）典型的停止或减速不同，3Laws Supervisor 旨在通过「力场」或「偏转」效应主动避免碰撞，同时仍继续朝向目标前进。因此，动态安全为生产区域增加了两种效率：(1) 机器人避免停止，因运行时间增加而更具生产力；(2) 基础设施更高效，因为维持足够或优秀安全水平所需的物理工作更少。不过，在必要时它仍会停止机器人。

这不应作为严格替代，而应与其它安全级系统、全局重规划、轨迹规划器和/或 Nav2 Collision Monitor 协同集成。传统系统的安全区域行为可以提供给 3Laws Supervisor，使其了解安全系统，以便在可能的情况下做出关于如何调整机器人轨迹而不触发它的明智决策。不过，Supervisor 也可作为独立解决方案提供避碰功能。

Supervisor 提供免费社区版 (Supervisor ROS CE) 和两个具有附加功能和支持的付费商业版。社区版提供与 Supervisor ROS 相同的避碰功能，适用于许多应用，但限于早期创业公司和研发。本教程仅关注社区版 Supervisor ROS (CE) 的功能。商业版 Supervisor Pro 包括附加功能，如：地理围栏、稳定化、配置限制、命令监控、高度限制、专业设置和支持等。要了解更多关于 Supervisor Pro 的信息，[请联系 3Laws Robotics](https://3laws.io/contact/)。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/3laws_stack.svg" alt="3LawsStack.svg" width="800">

> **注意**  
> 披露：本教程由 3Laws Robotics 与 Open Navigation 合作赞助。本教程的内容和演示由 Open Navigation 团队编写和执行。所分享的意见和想法是我们独立评估的诚实反映。

## 概念

AMR 和移动机器人的传统安全系统通常涉及在检测到障碍物时停止或减速机器人。这通常使用具有安全区域的 safety-rated 2D 激光雷达实现，当障碍物进入特定窗口时触发停止或减速。这些区域配置为确保机器人在与障碍物碰撞前能够安全停止，或减速到更安全的速度以避免潜在的未来碰撞——通常根据当前机器人速度状态调度安全区域。这些解决方案在正确实施时通常有效，但可能导致动态操作中的效率低下，并需要购买昂贵的 safety-rated 硬件。或者，AGV 可能使用静态安全措施，如光幕和物理隔离，需要重建且无法轻松重新配置。为机器人添加安全能力消除了采取静态安全措施的负担。

不需要安全评级或无法利用昂贵的 safety-rated 激光雷达的应用通常可以使用 Nav2 Collision Monitor 或类似工具在检测到障碍物时停止或减速机器人。这是一种基于软件的解决方案，监控机器人的传感器（激光雷达、深度相机、声纳等）以检测障碍物并触发停止或减速。这与传统 safety-rated 系统大致类似，但不提供相同级别的安全保证。然而，由于慢停性质，它具有相同的限制。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/solution_infographic.png" alt="solution_infographic.png" width="800">

Supervisor ROS 使用动态避碰方法来增强安全性，同时解决效率挑战并减少系统调谐负载。当在机器人附近检测到障碍物时，Supervisor 不是仅仅停止或减速，而是接管并实时调整机器人轨迹以避免碰撞，同时仍朝着目标前进——如果存在，还考虑上述较低级别的安全约束（Pro 版本）。这允许机器人动态响应环境，而在有可用操作时不会过早停止或减速，从而避免触发安全系统反应——提高吞吐量。不过，如有必要，它仍会像任何其他安全系统一样停止机器人。为获得最佳效果，系统仍应包含全局重规划机制和/或考虑碰撞的轨迹规划器。Supervisor 应补充这些系统，而不是完全替代它们以获得最大效果，特别是在快速移动、负载较重或动态较慢的机器人上。这可以使用户减少 Nav2 高度可配置但复杂的控制器参数的调谐量，更快进入市场。对于本地摇杆操作或通过远程监控系统进行远程操作的遥操作任务也非常有用，以避免因远程操作延迟导致的碰撞！

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/nav2_diagram_3laws.png" alt="Nav2Diagram_3laws.png" width="800">

> **注意**  
> Supervisor 应与某种全局重规划和/或避障轨迹规划器配合使用，以免 Supervisor 与轨迹规划器冲突，无法绕开障碍物而只能停止机器人。例如，若使用 Pure Pursuit 精确跟踪路径且没有全局重规划，当 Supervisor 偏离路径时，算法会尝试将机器人 steer 回路径上的障碍物。此时，沿路径向前移动的 command velocity「意图」被替换为驶入障碍物以纠正跟踪误差，与 Supervisor 避障尝试产生冲突。因此，建议使用某种全局重规划来避开障碍物和/或使用 MPPI 或 DWB 等避障轨迹规划器。不过，对于遥操作这不是问题，因为遥操作命令不会调整以跟踪路径。

若要了解更多 Supervisor 背后的技术，请查看 [3Laws Knowledge Base](https://docs.3laws.io/en/latest/sources/knowledge.html) 页面。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/3laws_amr2.gif" alt="3laws_amr2.gif" width="800">

## 0. 获取许可证密钥

Supervisor ROS 提供免费社区版，但仍需要许可证密钥才能使用。许可证密钥可通过 [3Laws Robotics Free-Trial](https://3laws.io/free-trial-new/) 页面申请，或从 3Laws 主页导航并点击右上角的「Get Started」。批准后，许可证密钥将发送到请求表单中提供的电子邮件地址。可在下面步骤 1 的 Supervisor 配置 GUI 中验证。

## 1. 安装

GUI 可按照 [3Laws Robotics Install Supervisor](https://docs.3laws.io/en/latest/sources/getting_started.html#install-supervisor) 提供的说明设置。要通过二进制文件安装 Supervisor，运行以下安装命令：

```
bash <(curl https://raw.githubusercontent.com/3LawsRobotics/3laws/master/install.sh)
```

如果当前终端未 source ROS 发行版，可能会提示您选择使用的 ROS 发行版和要安装的 Supervisor 版本。然后通过以下命令运行控制面板：

```
3laws control-panel autostart enable
```

若要在您自己的应用 Docker 镜像中安装此脚本，可以使用此脚本的 CLI 参数明确指定 ROS 发行版、架构、Ubuntu 版本和标签。

```
RUN bash <(curl https://raw.githubusercontent.com/3LawsRobotics/3laws/master/install.sh) -fy -r humble -a amd64 -v 22.04 -t latest
```

要在此 docker 容器中运行配置 GUI 服务器，您还需要在 Dockerfile 中使用以下 `entrypoint.sh` 来启动 Supervisor 控制面板和 rosbridge 服务器：

```
#!/bin/bash
set -e # Exit immediately if a command exits with a non-zero status

/opt/3laws/control_panel/control-panel-backend 8000 /opt/3laws/control_panel/build/ &
source /opt/ros/humble/setup.bash  # Replace with your ROS distribution if different
ros2 launch rosbridge_server rosbridge_websocket_launch.xml port:=9091 &
ros2 launch lll_supervisor supervisor.launch.py  # If you want it to run automatically only

bash
```

> **注意**  
> 首次启动 Supervisor 时（无论在 docker 容器内还是外），您可能会看到以下错误。它表示 Supervisor ROS 节点尚未配置，因此无法启动。由于我们接下来要配置它，这是正常的，后端控制面板仍在运行。若使用 Docker，配置后需要重启容器以使用新设置的配置运行 Supervisor 节点。

```
[supervisor-1] [2025-07-23 17:44:48.878] [error] bad file: /home/3laws/.3laws/config/supervisor.yaml
[supervisor-1] [2025-07-23 17:44:48.913] [critical] Exception thrown during 3laws Supervisor initialization
[supervisor-1] [2025-07-23 17:44:48.913] [info] Stopping 3laws Supervisor...
[supervisor-1] [2025-07-23 17:44:48.913] [info] 3laws Supervisor stopped!
[ERROR] [supervisor-1]: process has died [pid 56, exit code 1, cmd '/opt/ros/humble/lib/lll_supervisor/supervisor --ros-args --disable-stdout-logs --ros-args --params-file /tmp/launch_params_g1f3o7xg'].
```

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/page1.png" alt="page1.png" width="800">

无论使用二进制文件还是 Docker 镜像，您现在都可以运行 Supervisor 控制面板来配置 Supervisor 并将其部署到机器人。访问 [http://localhost:8080](http://localhost:8080) 时，您应看到 Supervisor 的 Web 控制面板，如下所示。

## 2. 初始配置演练

### 使用 Nav2 初始化配置

为简化 Supervisor 的配置，我们可以使用 `nav2_config_extractor_cli.py` 脚本从 Nav2 和/或 Robot Localization 配置文件中提取参数并初始化 Supervisor 配置。将来，这将直接集成到 Supervisor 控制面板中，但目前我们将手动运行此脚本并将其传入控制面板。

共享参数提取器的选项如下：

- `--verbose -v` 启用详细日志
- `--files` 要提取的 Nav2 参数文件路径的空格分隔列表
- `--output` 输出提取的共享配置的文件路径
- `--deconfliction` 处理共享配置重复可能值的策略（选项：'first' 使用第一个值，'last' 使用最后一个值，'prompt' 提示您选择要使用的值）

例如：

```
python3 nav2_config_extractor_cli.py \
  --files /path/to/nav2_params.yaml /path/to/robot_localization_params.yaml \
  --output /path/to/extracted_shared_configs.json \
  --deconfliction prompt
```

在控制面板提示时，导航到提取的共享配置文件并选择它。这将自动用您机器人的运动学、动态、topic、frame ID 和许多传感器配置预填充 Supervisor 配置。不过，您仍应仔细验证配置 GUI 中的条目，确保它们符合期望的行为。

### Supervisor 配置：General

现在我们从 Nav2 配置中提取了参数，可以完成 Supervisor 配置。

在上图所示的 landing page 上：

- 在「License Key」字段中输入您的许可证密钥。输入后，应自动验证并在 GUI 中显示许可证状态
- 命名此配置所属的机器人，可以是特定机器人或机器人模型，取决于配置的粒度
- 若尚未设置，选择 ROS TF 世界坐标系为 `map`

然后，展开 Advanced Settings 部分，若您的机器人在 2D 平面上运行（即大多数地面机器人和几乎所有室内机器人），将 `Project to SE2` 开关配置为启用。若在 3D 地形上户外工作，可以禁用以允许 Supervisor 在 3D 中运行。

还有其他高级设置可以配置，包括：

- Supervisor 进程 niceness，设置 Supervisor 进程的相对用户空间优先级。这与实时调度器优先级不同。
- 对传入消息重新打时间戳，为没有正确实现时间戳的消息添加当前时间戳。
- 与 supervisor 和控制面板端口重映射相关的参数。除非有特定需要，否则不建议更改这些。

> **注意**  
> 为最安全的操作，应禁用重新打时间戳，并验证系统中所有消息都正确打时间戳。对于入门，若对系统时间戳没有信心或希望使用仿真时间，重新打时间戳所有传入消息是可以的。

在此页面上完成更改后，点击页面底部的「Save」按钮保存配置，然后点击「Next」进入下一页。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/kinematics_perception.svg" alt="kinematics_perception.svg" width="800">

### Supervisor 配置：Robot Model

下一页用于设置机器人的运动学和动态模型。首先在框中选择最匹配您机器人的运动学模型。当前选项包括 Differential Drive 或 Omnidirectional。Ackermann 转向支持计划在未来版本中发布。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/page2.png" alt="page2.png" width="800">

接下来，选择用于 Supervisor 避碰计算的机器人形状。Supervisor 支持多种形状，包括：

- Sphere
- Box
- Capsule
- Point
- Cone
- Cylinder
- Mesh 文件

对于投影到 2D 的圆形机器人，`Sphere` 和 `Cylinder` 相同，在 2D 中投影为圆。对于方形或矩形机器人，使用 `Box`。若机器人形状不对称或形状复杂，可以使用 `Mesh` 提供自定义 mesh 文件，或选择包围机器人形状的外包形状。

根据所选形状填写机器人尺寸。若机器人原点不在机器人中心，还可以指定从机器人原点到形状中心的偏移。否则，将机器人碰撞形状的位置和旋转保留为默认单位值。

机器人的 frame ID 应从 Nav2 配置预填充，但如有需要可以更改。Supervisor 正确运行还需要静态定义其他 frame。需要定义的仅是 odometry 和感知源（若非 base frame ID）的 frame，我们将在后续的 Localization 和 Perception 配置步骤中使用。这些可以从 URDF 文件或使用 TF2 的 Echo 工具找到：

```
ros2 run tf2_ros tf2_echo <source_frame> <target_frame>

ros2 run tf2_ros tf2_echo lidar_link base_link # For example
```

若不确定使用哪个，请使用 direct dynamical model。最大速度应从 Nav2 配置预填充，但如有需要可以更改——特别是若在 Nav2 配置中定义了多个控制器插件。

若已表征机器人的里程计噪声模型，可以在此输入协方差对角值。否则，不必担心，可以保留默认值。

在此页面上完成更改后，点击页面底部的「Save」按钮保存配置，然后点击「Next」进入下一页。

### Supervisor 配置：Localization

下一页用于设置机器人的定位信息。此页中的定位 topic 提供 Supervisor 将在其中运行的参考坐标系。若不使用障碍物地图输入（即仅使用传感器数据），这应该是预填充的机器人里程计 topic（例如 `odom`）。若使用预定位的障碍物地图进行避碰，这应该是提供机器人在障碍物地图坐标系中位置的 topic。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/page3.png" alt="page3.png" width="800">

为定位 topic 订阅者选择 QoS 设置，通常为 System Default，深度为 10，并设置定位 topic 的大致更新频率。3Laws Default QoS 将与此匹配。使用标准 `nav_msgs/Odometry` 消息时，无需创建 mask。当消息的填充字段不符合 ROS frame 约定时使用。

若使用里程计 topic，协方差可以设置为与上一节相同。

Odometries topic 可设置为 3Laws 诊断工具，以提供机器人里程计数据质量和一致性的检查。若不关心这些诊断，可以留空。否则，填充要监控的每个里程计源，包括每个源有意义地提供哪些轴的信息。为每个 Odometry 源的 frame 选择 General 页面中设置的参考坐标系。若之前未设置，请现在返回设置。它现在将在下拉菜单中可用。

在此页面上完成更改后，点击页面底部的「Save」按钮保存配置，然后点击「Next」进入下一页。

### Supervisor 配置：Perception

下一页用于设置机器人接收感知数据的传感器。这些数据可以来自 2D 激光雷达、3D 激光雷达、深度相机或预定位障碍物。传感器的基本数据应从 Nav2 Costmap2D 配置中广泛预填充，但您需要调整它们以包含更多信息。若尚未默认，将传感器的 QoS 设置为 Sensor Data。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/page4.png" alt="page4.png" width="800">

添加有关传感器的附加信息（射线数、角度、范围、更新频率等），应从传感器文档中获取。若使用消费级激光雷达，考虑点击 Edit Perception parameters (advanced) 按钮并切换 `Accept laserscan with wrong size`。这些传感器由于低成本硬件限制，经常每次迭代提供与预期不同的射线数。因此，我们希望绕过 safety-rated 传感器的常规检查，以允许将其用于 Supervisor。类似地，将 Advanced Min distance mode 设置为 `SET_AT_INFINITY`，以便没有范围的读数设置为无穷大而非最小值。

为每个 Perception 源的 frame 选择 General 页面中设置的参考坐标系。若之前未设置，请现在返回设置。它现在将在下拉菜单中可用。

若提供一组预定位障碍物用于避碰，开启 Obstacles Map 并提供地图的 topic 名称。当前支持以下形式的障碍物：

- `lll_msgs/ObstacleArray`

在此页面上完成更改后，点击页面底部的「Save」按钮保存配置，然后点击「Next」进入下一页。

### Supervisor 配置：Control

此页帮助配置低级控制器的故障管理方法。例如，若使用编码器控制电机，这可以监控编码器数据以确保电机收敛到期望设定点。这是很少使用的功能，Supervisor 运行不需要——因此我们将跳过此部分。

### Supervisor 配置：Supervisor

最后一页用于设置 Supervisor 的系统参数。Supervisor Interface 部分突出显示输入 command velocity topic 和输出 Supervised topic 的配置。这应该预填充为输入 command velocity 的 `geometry_msgs/TwistStamped` topic 和输出 Supervised topic 的 `geometry_msgs/TwistStamped` topic，System Default QoS 深度为 10。因此，我们只需更新 topic 名称以匹配 Nav2 配置。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_3laws_supervisor/assets/page6.png" alt="page6.png" width="800">

将 Supervisor 输出信号设置为 `/cmd_vel_supervised` 以集成到 Nav2 后处理管道。我们稍后将其重映射为 Nav2 Collision Monitor 的输入。因此，将 Motion planning output signal 更改为 `/cmd_vel_smoothed` 以消费 Velocity Smoothed 消息。若不想同时使用 Nav2 Collision Monitor 和 Supervisor，可以将 `cmd_vel_supervised` 直接替换为 `/cmd_vel`。选择 Create Mask 按钮并创建 mask，`vx_cmd=0` 和 `wz_cmd=2`。

> **注意**  
> 专业提示：若将机器人系统设置为在 Nav2 输出上持续发布零值，Supervisor 可以在停止时基于接近的障碍物继续避碰！

将信号速率更新为与 Nav2 控制器更新速率相同。与定位参数类似，若使用标准 `geometry_msgs/TwistStamped` 消息，无需修改 mask。

Run-time Assurance Module 部分配置避碰的主要 Supervisor 参数。默认情况下这应该已启用。

若对障碍物的最小距离有容差，可以在此设置为 Collision distance threshold。filter rate 是 Supervisor 避碰计算的更新频率，开始时应保持 50 hz。

现在，您可以将 Aggressiveness、Conservativeness、Pointiness 和 Evasion Aggressiveness 的配置保留为默认值。这些参数控制 Supervisor 调整机器人轨迹以避免碰撞的积极程度。可以根据机器人的实际行为和您的应用需求稍后微调。

fault management 部分不是 Supervisor 运行所必需的，但可用于监控机器人的健康和性能。将 `Can resume on failure` 开关设为 on，以便在传感器和 command velocity 输入发生超时故障时可以恢复。我们将暂时跳过此部分的其余内容，但如有需要可以启用。

在 Advanced Settings 部分保持 Use Localization 禁用。这定义了 `MarkerArray` 可视化调试信息发布所参考的坐标系。

Robot Diagnostics 部分提供监控机器人诊断和健康的能力。这不是 Supervisor 运行所必需的，但可用于监控机器人的健康和性能。默认禁用，但如有需要可以启用并配置每个 topic 或进程源。还可以配置和监控单个节点以获取预期的输入和输出。

在此页面上完成更改后，点击页面底部的「Save」按钮保存配置。此时，所有 6 个选项卡应为白色，表示配置完整且有效。若任何选项卡为黄色，表示仍有需要填写的必填字段。完成后再次保存。

您现在应看到完整配置保存在 ~/.3laws/config/supervisor.yaml 中！查看 [tb4_supervisor.yaml](https://github.com/open-navigation/opennav_3laws_demonstration/blob/main/lll_nav2_warehouse_demo/config/tb4_supervisor.yaml) 获取 Turtlebot4 机器人的完整配置示例，可用于本教程中的仿真演示。只需确保将此文件移动到 ~/.3laws/config/ 目录，重命名为 supervisor.yaml，并输入您的 API 密钥和期望的机器人名称后再继续。

### 调试

若遇到问题，请查看 Supervisor 终端和 Supervisor 控制面板 Operations 选项卡中的日志（Supervisor 运行时）。若框为绿色，表示正在接收并成功处理数据。若为蓝色，表示正在接收数据但未正确处理。若为红色，表示根本没有接收数据。

当前，若使用 `use_sim_time` 运行 Simulation Time，需要始终开启重新打时间戳消息，以便使用系统时钟时间重新打时间戳。若消息使用仿真时间打时间戳，这可能导致框为蓝色。

设置完成后，查看机器人 mini-map，确保传感器 frame 正确，数据在机器人附近的正确区域处理。

### Turtlebot4 Supervisor 示例

本教程展示了 Supervisor 与 Nav2 在 Turtlebot4 机器人上的集成演示，使用 `nav2_bringup` 提供的标准仿真环境和地图。完整配置的 Supervisor 配置可在 [tb4_supervisor.yaml](https://github.com/open-navigation/opennav_3laws_demonstration/blob/main/lll_nav2_warehouse_demo/config/tb4_supervisor.yaml) 文件中找到。这是使用上述步骤创建的：

- 使用 `nav2_bringup/params/nav2_params.yaml` 中的 Nav2 配置提取共享参数
- 机器人名称设置为机器人计算机的主机名
- 世界名称验证为 `map`，高级设置 projected to SE2 已启用
- 模型验证为 differential drive，Capsule 碰撞形状半径 0.22m，高度 0.7m
- base frame 验证为 `base_link`，为 `rplidar_link` 和 `oakd_link` 添加了附加 frame 以处理传感器数据
- 使用 direct velocity model，验证速度限制为线性 -0.35 - 0.5 m/s，角速度 -1.9 - 1.9 rad/s
- Localization 使用 `/odom` topic，验证正确
- Perception 预填充 `/scan` topic 用于 2D 激光雷达。需要添加附加 scan 传感器元数据。本例中有 336 条射线，-3.14 到 3.14 弧度角度，范围 20 米。这些从仿真的 `/scan` topic 获取。在高级设置中，启用了 Accept laserscan with wrong size，因为这是每次迭代可能提供不同射线数的廉价激光雷达
- 在 Supervisor 部分，motion planning topic 设置为 `/cmd_vel_smoothed`，Supervisor 输出信号设置为 `/cmd_vel_supervised`
- 将 Supervisor 设置设为 Aggressiveness 1.5、Conservativeness 0.01、Pointiness 0.0 和 Evasion Aggressiveness: 500
- 设置 0.25 米的 collision distance threshold 以获得良好的缓冲

## 3. Nav2-Supervisor 配置

### Collision Monitor 集成

现在有了 Supervisor 配置，我们需要重映射 Nav2 的 command velocity topic 以将 supervisor 集成到管道中。从步骤 1，我们将 motion planning（即 Nav2）topic 设置为 `/cmd_vel_smoothed`。因此，我们需要将 Collision Monitor 的输出设置为此 topic，以便新的后处理管道为：

```
/cmd_vel_nav (Controller Server)
--> /cmd_vel_smoothed (Velocity Smoother)
--> /cmd_vel_supervised (Supervisor)
--> /cmd_vel (Collision Monitor)
--> Robot Base Controller
```

在 Nav2 参数文件中，将 Collision Monitor 中的 `cmd_vel_in_topic` 更改为 `/cmd_vel_supervised`。

```
collision_monitor:
  ros__parameters:
    base_frame_id: "base_footprint"
    odom_frame_id: "odom"
    cmd_vel_in_topic: "cmd_vel_supervised" # <-- Changed from cmd_vel_smoothed
    cmd_vel_out_topic: "cmd_vel"
```

若不想使用 Collision Monitor，可以跳过此步骤，让 `/cmd_vel_smoothed` 发送到 Supervisor，直接输出 `/cmd_vel`。若使用 Approach Footprint Collision Monitor 配置或仅使用 stop zone，这可能与 Supervisor 冗余。

### Controller 配置

Nav2 可能需要一些自定义配置以在其自主工作流程中最好地利用 Supervisor。对控制器的更改取决于它使用的控制算法类别：

- Advanced、predictive 或 reactive
- Geometric 或 algebraic

对于考虑碰撞并主动避障的 advanced、predictive 或 reactive 控制器，我们不需要修改控制器的碰撞检测系统。由于这些控制器在路径被阻塞时会自动偏离路径并找到绕开障碍物的方法，这可以保留。Supervisor 在某些情况下可能会操纵此命令以提供额外的障碍物安全裕度，它更像配对伙伴。虽然不需要重规划，因为这些算法可以偏离路线绕开障碍物，但在有特别大障碍物的环境中利用它可能有益。使用 Supervisor 时，这些控制器可以重新调谐为更积极，或不需要如此精细的避碰调谐。

对于 Regulated Pure Pursuit 和 Graceful 等 Geometric 算法，必须禁用碰撞检测和避障管道，以免控制器在检测到路径上的障碍物时放弃并停止导航。相反，责任将转移给 Supervisor 以检测障碍物并在必要时偏离或停止机器人。这通过在每个算法的配置中设置 `use_collision_detection: False` 轻松完成。Supervisor 需要额外的操作空间，因路径上的碰撞而立即失败导航任务会阻止它介入。建议将这些更基础的路径跟踪方法与重规划配对，以帮助绕开大障碍物。增加 geometric 算法使用的 lookahead 距离也可能有益。

### Launch 集成

要为您的应用启动 Supervisor，可以在 bringup 包中使用以下 launch 文件。

```
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription, ExecuteProcess
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import PathJoinSubstitution, EnvironmentVariable
import os

def generate_launch_description():
    launchDesc = LaunchDescription()
    # If the Supervisor package is available on system (debian install)
    # then include the supervisor launch file
    pkg = get_package_share_directory("lll_supervisor")
    launchDesc.add_action(
        IncludeLaunchDescription(
            PythonLaunchDescriptionSource(
                PathJoinSubstitution(
                    [
                        get_package_share_directory("lll_supervisor"),
                        "launch",
                        "supervisor.launch.py",
                    ]
                )
            )
        )
    )

    return launchDesc
```

就是这样——您已准备好将 Supervisor 与 Nav2 配合使用！重新构建 Nav2 配置包，即可开始。

## 4. Nav2 Turtlebot4 仿真演示

在此演示中，我们使用 `nav2_bringup` 中的 Nav2 Turtlebot4 仿真和 Nav2 Route Server，在路径图中间插入托盘以阻塞路线。此演示旨在模拟工业应用，除非绝对必要（因阻塞），机器人不应偏离车道。车道由 Route Server 的 depot 地图路径图定义，自主软件将路径图生成的路径发送给控制器跟踪，不知道阻塞情况。没有路线路径重规划，也不计算自由空间规划。

Nav2 控制器可以调谐以跟踪路径并在需要时避障，但这对于给定应用和硬件系统可能繁琐且耗时。然而，使用 Supervisor 可以实现类似行为，如下所示。

[▶ 观看视频](https://www.youtube.com/watch?v=LEaFQItPP98)

这清楚地展示了 Supervisor 与 Regulated Pure Pursuit 控制器配对时，如何克服它面临的一些挑战，而无需停止、导航失败或在系统级恢复分支的行为树配置中执行恢复行为。机器人使用低参数、易于配置的控制器跟踪路径，并在必要时偏离路线以避开障碍物。虽然建议将此类 geometric 技术与动态重规划配对以协助避开大障碍物，但这展示了一个可以完全由 Supervisor 处理的情况——尽管重规划会进一步优化效率。

此外，我们可以看到 MPPI 也能比否则更快地通过此目标导航，利用 Supervisor 提供的微调来承诺新的解空间。这种更快的判断提高了系统的到达时间性能。虽然 MPPI 本身能够克服此障碍物，但在许多此类阻塞和设施中许多机器人上，增加的吞吐量可以在整个机器人解决方案中获得可衡量的效率提升。

请注意，当路径上没有障碍物时使用 Regulated Pure Pursuit 等精确路径跟踪算法，当存在障碍物时切换到动态重规划和/或 advanced 控制器时，可以通过设计的行为树中间配置创建类似效果。然而，这需要更多设置和管理工作，且仅在需要严格管理机器人行为时才提供益处。若使用重规划和 MPPI（以及中间到 advanced 的应用特定行为树），在此类情况下使用 Supervisor 的改进相对有限，但可以 (a) 略微提高吞吐量，(b) 作为更大安全故事的一部分提供额外的分层避碰，以及 (c) 减少预测控制器在接近障碍物时最繁琐的微调。

## 5. 硬件演示

硬件演示在 bin-picking 环境中进行。两个双面通道使用 Nav2 Route Server 配置，模拟仓库或工厂的车道。每条路径车道设为双向，以故意造成两个机器人之间的冲突，演示多机器人和动态障碍物冲突避障。如前所述，Regulated Pure Pursuit Controller 的避障已禁用，使用 Supervisor 避开机器人并为货架留出最大通过空间。每个机器人在 bin picking 区域前端的 staging point 初始化并发送到随机目标。机器之间的解冲突和偏离路径以为货架提供额外间隙如下所示：

[▶ 观看视频](https://www.youtube.com/watch?v=jhCvL0TqG04)

为进一步测试 Supervisor 能力，机器人从最左侧货架起点发送到右侧，以创建人机交互测试环境。下面可以看到 Supervisor 如何处理各种动态障碍物，在没有重规划或更 advanced Nav2 控制器算法辅助的情况下解决冲突。注意：通常对于此类任务，建议在生产环境中使用 MPPI 或 DWB 等控制器，以便 Supervisor 专注于按需偏离，而不是完全依赖它进行智能和自主行为。这是孤立展示在极端情况下可以实现什么，而自主控制器不尝试避碰。

[▶ 观看视频](https://www.youtube.com/watch?v=kJV_XGtQFVo)

如上所示，这可用于减少系统停止次数，使解决方案提高吞吐量和任务中的平均速度。这避免了机器人停止并等待人类或其他障碍物离开安全区域的情况。Supervisor 的「力场」效应允许机器人继续移动并朝着目标前进，同时仍避免碰撞。

### 狭窄门道

穿过狭窄门道通常是自主导航系统的重大挑战。困难在于精确定位机器人在门道中心，以确保最小间隙的机器人能够可靠且优雅地通过。传统的路径规划和控制算法通常在此场景中挣扎，因为与规划路径的微小偏差可能导致与门框摩擦或在入口处犹豫。

3Laws Supervisor 在此类情况下表现出色，提供实时轨迹调整，自然地将机器人与狭窄通道中心对齐。无需精确路径跟踪或复杂的控制器调谐，Supervisor 的偏转场效应温和地引导机器人保持与门道两侧的安全间隙。这导致平滑、自信地通过狭窄空间，无需停止、重规划或恢复行为。

下面的视频演示 Supervisor 使机器人能够轻松穿过狭窄门道，在整个通过过程中保持正确的对齐和间隙：

[▶ 观看视频](https://www.youtube.com/watch?v=v33rg1q2EtM)

如演示所示，Supervisor 处理狭窄通道的能力使其对以下情况特别有价值：

- 具有标准门道的办公室和仓库环境中的室内导航
- 具有大 footprint 或最小间隙裕度的机器人
- 远程操作员可能难以判断间隙的 tight space 中的遥操作
- 减少针对特定环境特征的大量控制器参数调谐需求

## 6. 资源

更多详细信息可在以下文档中找到：

- [https://3laws.io/](https://3laws.io/)
- [https://docs.3laws.io/en/latest/](https://docs.3laws.io/en/latest/)

相关 GitHub 仓库：

- [https://github.com/open-navigation/opennav_3laws_demonstration](https://github.com/open-navigation/opennav_3laws_demonstration)
- [https://github.com/3LawsRobotics/3laws-demos/tree/master](https://github.com/3LawsRobotics/3laws-demos/tree/master)

我们还有一段有趣的视频（没有自然合适的位置，但值得一看）！

[▶ 观看视频](https://www.youtube.com/watch?v=fGc6fDwxchQ)
