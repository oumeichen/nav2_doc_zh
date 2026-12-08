# 使用 Docking Server

> 原文：[Using Docking Server](https://docs.nav2.org/tutorials/docs/using_docking.html)  
> 所属：[General Tutorials](../index.md)

- [概述](#overview)
- [环境要求](#requirements)
- [ChargingDock 插件](#chargingdock-plugins)
- [Dock Database](#dock-database)
- [配置 Docking Server](#configuring-docking-server)
- [将 Docking Server 添加到 Launch](#adding-docking-server-to-launch)
- [Docking Action API](#docking-action-api)
- [综合示例](#putting-it-all-together)

## 概述 {#overview}

本教程展示如何在 Nav2 机器人系统中使用 Docking Server。Docking Server 是通用框架，可与任意类型机器人和 dock 配合实现自动 docking。这通过 `ChargingDock` 和 `NonChargingDock` 插件实现 dock  specifics，如使用传感器数据检测 dock 位姿、检测机器人何时与 dock 接触、以及何时成功开始充电。

docking server 配置可包含多种不同 `ChargingDock` 和 `NonChargingDock` 插件类型 dock 的数据库，以处理广泛的 docking 位置和硬件 dock 版本。包内包含示例 `SimpleChargingDock` 和 `SimpleNonChargingDock` 插件，包含机器人 docking 非常常见的特性和方法。它们支持充电站以及与静态基础设施（如传送带）或动态 docking（如托盘）位置的 docking。

你很可能也能直接使用它入门，而无需开发自己的 dock 插件。

docking 流程如下：

1. 接收 action 请求并获取 dock 的插件及其位姿
2. 若机器人不在 dock staging 位姿的 prestaging 容差内，导航至 staging 位姿
3. 使用 dock 插件初步检测 dock 并返回 docking 位姿
4. 进入 vision-control 循环，机器人尝试到达 docking 位姿，同时 vision 系统持续 refine
5. 检测到接触或开始充电后退出 vision-control 循环
6. 等待充电开始（如适用）并返回成功

感谢 NVIDIA 赞助 Docking Server 包和本教程！可在 [nova_carter_docking 包](https://github.com/NVIDIA-ISAAC-ROS/nova_carter/tree/main/nova_carter_docking) 中找到如何使用 Nav2 和此工作 dock Nova Carter 机器人！

[▶ 观看视频](https://www.youtube.com/watch?v=leiGkSVnQak)

## 环境要求 {#requirements}

假设已本地安装或构建 ROS2 和 Nav2 依赖包，包括 `opennav_docking`。请确保 Nav2 项目也已本地构建，参见 [Build and Install](../../development-guides/01_build_and_install/index.md)。

完整概念说明、参数和 API 见 `opennav_docking` README。

## ChargingDock 插件 {#chargingdock-plugins}

`opennav_docking_core::ChargingDock` 和 `opennav_docking_core::NonChargingDock` 插件用于从通用框架中抽象机器人和 dock  specifics。这使系统能利用此框架，并提供检测 dock 当前位姿、机器人何时充电、以及何时接触的方法。

幸运的是，若干常见 ROS API 允许我们创建 semi-generalized 的 `SimpleChargingDock` 和 `SimpleNonChargingDock` 插件，只要用户提供 `JointState`、`BatteryState` 和检测到的 dock 位姿 `PoseStamped` 话题，即可开箱即用 docking。不过，你的系统仍需要为每种要使用的 dock 类型提供适用的 `ChargingDock` 或 `NonChargingDock` 插件。

插件有几个关键 API：

- `PoseStamped getStagingPose(const Pose & pose, const string & frame)`：必须根据 dock 位置和帧提供预 docking staging 位姿。
- `bool getRefinedPose(PoseStamped & pose)`：必须提供检测到的（或 pass through）dock 位姿
- `bool isDocked()`：是否已与 dock 接触
- `bool isCharging()`：docked 后是否已开始充电（仅 charging dock）
- `bool disableCharging()`：undocking 时应禁用充电（若由机器人控制，仅 charging dock）
- `bool hasStoppedCharging()`：undocking 时是否已成功停止充电（仅 charging dock）
- `bool isCharger()`：是否为 charging 类型 dock
- `DockDirection getDockDirection()`：dock 方向（机器人应 forwards、backwards 等驶上 dock）
- `bool shouldRotateToDock()`：机器人是否应旋转以 dock（例如，无检测时执行 backward docking）

`SimpleChargingDock` 为这些 API 提供常见选项实现：

- `getStagingPose`：从 dock 位姿找到带平移和旋转的相对偏移位姿
- `getRefinedPose`：将 `PoseStamped` 类型的检测位姿话题滤波到 fixed frame，或若未启用检测则为 pass through 函数返回 dock 数据库位置
- `isDocked`：若相对 dock 的位姿容差满足，或若启用则 `JointStates` 电机检测到因驶入 dock 表面 stall 的明显 spike，则视为 docked
- `isCharging`：若 `isDocked` 或若启用则 `BatteryState` 电流超过阈值，则返回 charging（仅 charging dock）
- `disableCharging`：始终 `true`，认为离开 dock 时禁用充电为自动（仅 charging dock）
- `hasStoppedCharging`：`isCharging` 的逆（仅 charging dock）

因此，对于测试（无检测、无电池信息、无 joint state 信息）和实际应用（dock 检测、电池状态、joint state 信息），都可使用此 dock 插件。即使只有部分信息可用也可使用。若机器人或 dock 不属于这些实现（如使用无法转换为 ROS 标准类型的自定义电池或检测消息），可能需要构建自己的插件。不过，可假设关闭这些设置并 blind dock 使用 `SimpleChargingDock` 入门。非充电 docking 需求有等价的 `SimpleNonChargingDock` 插件。

若目前没有 dock 检测方法，可使用 Apriltag 和 [isaac_ros_apriltag](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_apriltag) 或 [ROS image_proc](https://github.com/ros-perception/image_pipeline/blob/rolling/image_proc/src/track_marker.cpp) 节点轻松完成 dock 检测。若使用 Jetson 平台，使用 Isaac ROS 获得 GPU 优化 pipeline。默认支持此功能，见 `nova_carter_docking` 示例。

> **注意**
>
> 请注意，为获得最高质量和可靠的 docking，应提供检测到的 dock 位姿、充电用电池状态信息，以及 motor controller effort。

## Dock Database {#dock-database}

要 dock 机器人，必须提供环境中要使用的 dock 集合。这通过 docking server 的 Dock Database 完成，包含 dock 集合、其实例类型和共享插件集。插件与 dock 实例分离，以便许多实例共享同一插件，在空间中可能有数十或更多 dock 时节省内存和网络开销。

dock 插件必须在 docking server 配置文件中提供。不过，dock 实例可在配置文件中提供，或在提供的文件路径中提供，以将 server 配置与特定应用环境解耦。下方示例 inline 配置 docking 插件和 dock 实例，其中一种 dock 类型（`nova_carter_dock`）指定 3 个实例：home dock 和 2 个 general shared fallback dock。dock 可在任意参考帧中以 `[x, y, theta]` 指定，只要 TF 知晓它们。请用你自己的 docking 插件和地图中的 dock 位置更新。

```
docking_server:
  ros__parameters:
    # Types of docks
    dock_plugins: ['nova_carter_dock']
    nova_carter_dock:
      plugin: 'opennav_docking::SimpleChargingDock'
      # More parameters exist here that we will discuss later in the tutorial

    # Dock instances
    docks: ['home_dock','flex_dock1', 'flex_dock2']
    home_dock:
      type: 'nova_carter_dock'
      frame: map
      pose: [0.0, 0.0, 0.0]
    flex_dock1:
      type: 'nova_carter_dock'
      frame: map
      pose: [10.0, 10.0, 0.0]
    flex_dock2:
      type: 'nova_carter_dock'
      frame: map
      pose: [30.0, 30.0, 0.0]

    # Or use
    # dock_database: /my/path/to/dock_database.yaml

```

下方为独立 `dock_database.yaml` 的 analog，可通过 `dock_database` 参数提供给 `docking_server`。

```
docks:
  home_dock:
    type: "nova_carter_dock"
    frame: "map"
    pose: [0.0, 0.0, 0.0]
  flex_dock1:
    type: "nova_carter_dock"
    frame: "map"
    pose: [10.0, 10.0, 0.0]
  flex_dock2:
    type: "nova_carter_dock"
    frame: "map"
    pose: [20.0, 20.0, 0.0]

```

注意必须提供至少 1 个 dock 插件和 1 个 dock 实例。Docking Server 的 Action API 可单独接收 dock 实例信息以 bypass 数据库，但其插件必须存在于 server 配置中。若计划仅使用此 API，可设置 `dummy_dock`。通常 wise 的做法是在数据库中设置 dock，并使用 Docking Server API 通过实例 Dock ID dock，以将 dock 语义信息与 action 请求解耦（否则应用需拥有所有 dock 位置），但 bypass 数据库对测试和可移动 docking 目标有用。

地图中的 dock 位姿可用常用地图编辑工具标注，通过 rviz2 的 `/clicked_point` 获取，或测量位置。

## 配置 Docking Server {#configuring-docking-server}

有了与 dock 交互的插件并指定了地图中 dock 位置后，即可配置 docking server。本示例使用 Nvidia-Segway Nova Carter Robot，演示源码见 `nova_carter_docking` 包。完整参数列表及说明见 [Docking Server](https://docs.nav2.org/configuration/packages/configuring-docking-server.html#configuring-docking-server)。

下方为 Nova Carter 机器人使用的示例配置。值得注意的是 `fixed_frame` 设为 `odom` 而非 `map`，以将定位误差与 docking 流程解耦。我们还对所有 `dock_database` 文件中指定的 `N` 个 dock 使用一种 dock 插件 `nova_carter_dock`。

simple charging dock 插件使用距 dock 数据库位姿 70cm 的 staging 偏移进行 staging。此 staging 位姿选得足够近以检测 dock，又足够远以留出 maneuvering 空间，应对预期 dock 移动或定位误差。

由于 `JointStates` 的 `use_stall_detection` 为 `false`，一旦在 docking 位姿 `docking_threshold`（5cm）内即视为成功 docked。docking 位姿指定为检测位姿并应用 `external_detection_*` 偏移，以 account 机器人相对检测 feature 的预期 docking 位姿。本示例使用 Apriltag，因此对 Apriltag 检测帧应用旋转，并 `-0.18` 平移偏移以 account 机器人 docked 时相对 tag 位姿的位姿。由于 `use_external_detection_pose` 和 `use_battery_status` 均启用，我们同时使用检测到的 dock 位姿（apriltag）和电池状态信息判断是否充电。

最大速度 15 cm/s，缓慢小心倒车驶入 dock，若未检测到充电或在尝试期间丢失检测 dock track，将重试 docking 3 次。

```
docking_server:
  ros__parameters:
    controller_frequency: 50.0
    initial_perception_timeout: 5.0
    wait_charge_timeout: 5.0
    dock_approach_timeout: 30.0
    undock_linear_tolerance: 0.05
    undock_angular_tolerance: 0.1
    max_retries: 3
    base_frame: "base_link"
    fixed_frame: "odom"
    dock_backwards: false
    dock_prestaging_tolerance: 0.5

    # Types of docks
    dock_plugins: ['nova_carter_dock']
    nova_carter_dock:
      plugin: 'opennav_docking::SimpleChargingDock'
      docking_threshold: 0.05
      staging_x_offset: -0.7
      use_external_detection_pose: true
      use_battery_status: true
      use_stall_detection: false

      external_detection_timeout: 1.0
      external_detection_translation_x: -0.18
      external_detection_translation_y: 0.0
      external_detection_rotation_roll: -1.57
      external_detection_rotation_pitch: -1.57
      external_detection_rotation_yaw: 0.0
      filter_coef: 0.1

    # Sep. file of dock instances so config file can be used in multiple locations
    dock_database: /my/path/to/dock_database.yaml

    controller:
      k_phi: 3.0
      k_delta: 2.0
      v_linear_min: 0.15
      v_linear_max: 0.15

```

## 将 Docking Server 添加到 Launch {#adding-docking-server-to-launch}

现在可将此 server 添加到 launch 文件，并指定此参数文件路径（或添加到主共享配置文件）。

```
nova_carter_dock_params_dir = os.path.join(
        get_package_share_directory('nova_carter_docking'), 'params')
params_file = default_value=os.path.join(nova_carter_dock_params_dir, 'nova_carter_docking.yaml')

docking_server = Node(
    package='opennav_docking',
    executable='opennav_docking',
    name='docking_server',
    output='screen',
    parameters=[params_file],
)

```

> **注意**
>
> Docking Server 与 Nav2 中其他节点一样也是 composible 节点，因此也可使用 `LoadComposableNodes/ComposableNode` 在 Nav2 进程内启动。

## Docking Action API {#docking-action-api}

docking 和 undocking 的 API 相对简单。

`DockRobot` action 有两种主要模式：使用 dock 数据库或在 action 中指定 dock。若使用数据库，设 `use_dock_id = True`（默认），只需指定要使用的 `dock_id`，如 `home_dock`、`flex_dock1` 或任意 dock 实例。若 bypass 数据库，`use_dock_id` 必须为 false，且必须 fully 指定 `dock_pose`、`dock_type` 以弥补数据库中缺少的 entry 元数据。这要求 action 调用者知晓所有 dock，而非推入 Docking Server 数据库，不推荐。

可选地，若超出 pre-staging 容差，可使用 `navigate_to_staging_pose = False` 禁用 Nav2 导航至 staging 位姿，或设置 staging 导航最大时间 `max_staging_time`。

```
#goal definition
bool use_dock_id True  # Whether to use the dock_id or dock_pose fields
string dock_id  # Dock name or ID to dock at, from given dock database

geometry_msgs/PoseStamped dock_pose  # Dock pose
string dock_type  # If using dock_pose, what type of dock it is. Not necessary if only using one type of dock.

float32 max_staging_time 1000.0  # Maximum time for navigation to get to the dock's staging pose.
bool navigate_to_staging_pose True  # Whether or not to navigate to staging pose or assume robot is already at staging pose within tolerance to execute behavior

---
#result definition
bool success True  # docking success status
uint16 error_code 0  # Contextual error code, if any
uint16 num_retries 0  # Number of retries attempted

---
#feedback definition
uint16 state  # Current docking state
builtin_interfaces/Duration docking_time  # Docking time elapsed
uint16 num_retries 0  # Number of retries attempted

```

结果中可获得 action 是否成功、失败时的 error code，以及尝试的重试总次数。执行期间提供当前 docking 状态的 feedback——仅在事件发生时 irregular 发布。包含 state、当前 attempted docking 总 elapsed duration 和当前重试次数。若应用需要，可从 action client 获取 feedback。

`UndockRobot` action 更简单。除 `dock_type` 外无必需 goal 字段（若 undocking 在 server 实例未 dock 机器人时调用以存储当前状态信息，如 dock 上重启后）。无 feedback，返回 `success` 状态和出问题时 `error_code`。

```
#goal definition
string dock_type
float32 max_undocking_time 30.0 # Maximum time to undock

---
#result definition
bool success True  # docking success status
uint16 error_code 0  # Contextual error code, if any

---
#feedback definition

```

## 综合示例 {#putting-it-all-together}

若尚未完成，此时应创建 dock 插件（或使用 `SimpleChargingDock`）、配置文件和 launch 文件——以及 apriltag 或其他检测器所需的任何其他节点。本教程使用的示例包见 `nova_carter_docking` 包，包含配置文件和含 apriltag 检测器及 `PoseStamped` 位姿发布器的 launch 文件。

若对 Apriltag 和 Nvidia Jetson 感兴趣，使用的 tag 见 `media/` 目录，launch 文件 `isaac_apriltag_detection_pipeline.launch.py` 会全部设置。若不使用 Jetson，可将 Isaac ROS apriltag 检测器替换为 `image_proc`。

可使用 `nova_carter_docking` 根目录的 `demo.py` 脚本测试。它将机器人位姿设为 virtually dock 的 staging 位姿以 bypass 导航至 staging 位姿并立即尝试 docking，然后无限循环 docking 和 undocking。这对首次 setup 尝试 docking、refine 检测偏移和获取完整系统可靠性指标很有用。见下方视频！

[▶ 观看视频](https://www.youtube.com/watch?v=J3ygkehttlg)

请注意机器人能够克服：

- 距 dock staging 位姿较远，只要 dock 在视野内
- 检测 dock 偏移并计算控制成功 dock——包括我们在运行期间和运行之间手动移动它时
- 由于检测和充电状态 feedback，以 100% 成功率重复 dock

此脚本演示 Docking Server 的基本用法。但它不使用你设置的 pre-mapped dock 位置 dock 数据库。启动 Nav2 并在地图中定位机器人后，可调整 `dockRobot()` 接收所需 `dock_id` 并执行 docking。然后可在非 trivial 环境中看到完整 docking 系统！

```
def dockRobot(self, dock_id = ""):
    """Send a `DockRobot` action request."""
    print("Waiting for 'DockRobot' action server")
    while not self.docking_client.wait_for_server(timeout_sec=1.0):
        print('"DockRobot" action server not available, waiting...')

    goal_msg = DockRobot.Goal()
    goal_msg.use_dock_id = True
    goal_msg.dock_id = dock_id  # if wanting to use ID instead

    print('Docking at ID: ' + str(dock_id) + '...')
    send_goal_future = self.docking_client.send_goal_async(goal_msg,
                                                            self._feedbackCallback)
    rclpy.spin_until_future_complete(self, send_goal_future)
    self.goal_handle = send_goal_future.result()

    if not self.goal_handle.accepted:
        print('Docking request was rejected!')
        return False

    self.result_future = self.goal_handle.get_result_async()
    return True

...

dock_id = 'home_dock'
tester.dockRobot(dock_id)

```

[▶ 观看视频](https://www.youtube.com/watch?v=uHT5TeHJqZg)

根据机器人相对 dock 的位姿和 pre-staging 容差设置，Nav2 可能在 docking 前尝试导航至 staging 位姿。若要禁用，设 `goal_msg.navigate_to_staging_pose = False`，则 Docking 立即触发。上方视频中可见两者。

不想从 Python 或 C++ 脚本调用 Docking Server，而想在 Autonomous Behavior Tree 中使用？见 `opennav_docking_bt` 中的 `DockRobot`、`UndockRobot` Behavior Tree 节点，从应用行为树调用 Docking Server——并提供 `XML` 示例。注意若使用 `navigate_to_staging_pose = True`，不能从 Nav2 Behavior Tree 内调用 `DockRobot`，只能从更高层 autonomy 树调用，因为它递归调用 Nav2。若要从 Nav2 BT 内调用 `DockRobot`，必须 roughly 预先将机器人 staging 到 dock 附近（作为导航 goal 应很容易）。不过，可从任意 behavior tree 调用 `UndockRobot`！

祝 docking 愉快！
