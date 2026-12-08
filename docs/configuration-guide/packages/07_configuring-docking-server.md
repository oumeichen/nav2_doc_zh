# 配置 Docking Server（Configuring Docking Server）

> 原文：[Configuring Docking Server](https://docs.nav2.org/configuration/packages/configuring-docking-server.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/open-navigation/opennav_docking)。

`opennav_docking` 中的 Docking Server 实现了机器人 docking 与 undocking 的服务器。目标可以是充电站（即 dock），也可以是非充电 docking 位置，例如传送带末端或托盘。它使用针对特定平台的插件 dock 实现，使框架能泛化到多种不同运动学模型、充电方式、传感器模态、充电类型等的机器人。它还能处理包含多种不同 docking 位置与 dock 模型的数据库，以应对异构环境。该任务 server 设计为由应用 BT 或自主应用调用，在任务完成或电量低时进行 docking——而非在 navigate-to-pose action 内部（不过 undock 可从 navigate action 内部调用！）。

感谢 NVIDIA 赞助本 Docking Server 包！

## 参数（Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `controller_frequency` | double | 50.0 | 视觉-控制循环的控制频率（Hz）。 |
| `initial_perception_timeout` | double | 5.0 | 等待获得 dock 初始感知的超时（秒）。 |
| `wait_charge_timeout` | double | 5.0 | docking 后等待充电开始的超时（秒）。 |
| `dock_approach_timeout` | double | 30.0 | 尝试视觉-控制接近循环的超时（秒）。 |
| `undock_linear_tolerance` | double | 0.05 | 在 staging pose 退出 undocking 控制循环的容差（米）。 |
| `undock_angular_tolerance` | double | 0.05 | 在 staging pose 退出 undocking 循环的角度容差（rad）。 |
| `rotation_angular_tolerance` | double | 0.05 | 启用 `rotate_to_dock` 时退出旋转循环的角度容差（rad）。 |
| `max_retries` | int | 3 | 最大重试次数。 |
| `base_frame` | string | "base_link" | 控制律使用的机器人基座坐标系。 |
| `fixed_frame` | string | "odom" | 使用的固定坐标系，建议使用平滑的里程计坐标系而非 map。 |
| `odom_topic` | string | "odom" | 启用 `rotate_to_dock` 时用于里程计数据的话题。 |
| `odom_duration` | double | 0.3 | 缓冲里程计命令以估计机器人速度的时间（秒）。 |
| `dock_backwards` | bool | false | 机器人 docking 时是向前还是向后运动。该参数已弃用。请改用 dock 插件的 `dock_direction` 参数。 |
| `dock_prestaging_tolerance` | double | 0.5 | 从 staging pose 到绕过导航的 L2 距离（X、Y、Theta）。 |
| `dock_plugins` | vector\<string\> | N/A | 要加载的一组 dock 插件。 |
| `dock_database` | string | N/A | 用于此环境的 dock 数据库文件路径。使用 `docks` 或此参数。 |
| `docks` | vector\<string\> | N/A | 替代 `dock_database`，在参数文件本身中指定的一组 dock。使用 `dock_database` 或此参数。 |
| `navigator_bt_xml` | string | "" | 若非默认，Navigator 使用的 BT XML。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |
| `controller.k_phi` | double | 3.0 | 角度变化率相对于目标距离的比率。必须 > 0。 |
| `controller.k_delta` | double | 2.0 | 较高值使收敛到目标更快。 |
| `controller.beta` | double | 0.4 | 按路径曲率成比例降低线速度的参数。增大该值线性降低速度（v(t) = v_max / (1 + beta * \|curv\|^lambda)）。 |
| `controller.lambda` | double | 2.0 | 按路径曲率成比例降低线速度的参数。增大该值指数降低速度（v(t) = v_max / (1 + beta * \|curv\|^lambda)）。 |
| `controller.v_linear_min` | double | 0.1 | 接近 dock 的最小速度。 |
| `controller.v_linear_max` | double | 0.24 | 接近 dock 的最大速度。 |
| `controller.v_angular_max` | double | 0.75 | 接近 dock 的最大角速度。 |
| `controller.slowdown_radius` | double | 0.25 | 距终点开始减速的半径。 |
| `controller.deceleration_max` | double | 2.5 | 最大减速度（m/s²），用于根据到目标的距离计算速度限制。 |
| `controller.rotate_to_heading_angular_vel` | double | 1.0 | 启用 `rotate_to_dock` 时旋转到目标航向的角速度（rad/s）。 |
| `controller.rotate_to_heading_max_angular_accel` | double | 3.2 | 启用 `rotate_to_dock` 时旋转到目标航向的最大角加速度（rad/s²）。 |
| `controller.use_collision_detection` | bool | true | 是否使用碰撞检测以避免障碍物。 |
| `controller.costmap_topic` | string | "local_costmap/costmap_raw" | 用于碰撞检测的原始 costmap 话题。 |
| `controller.footprint_topic` | string | "local_costmap/published_footprint" | costmap 坐标系中的 footprint 话题。 |
| `controller.transform_tolerance` | double | 0.1 | 发布变换的 post-date 时间，表示该变换在未来仍有效。 |
| `controller.projection_time` | double | 1.0 | 向前预测碰撞的时间（秒）。 |
| `controller.simulation_time_step` | double | 0.1 | 投影的时间步长（秒）。 |
| `controller.dock_collision_threshold` | double | 0.3 | 距 dock pose 忽略碰撞的距离（米），即机器人在该距离内不检查碰撞，因为机器人将与 dock 接触。当与 dock 无物理接触时设为 `0.0`。 |

> **注意**
>
> `dock_plugins` 以及 `docks` 或 `dock_database` 之一为必填项。

## SimpleChargingDock 参数（SimpleChargingDock Parameters）

Simple Charging Dock 是提供的充电 dock 插件，可处理多种 dock 与常见技术。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `<dock_name>.staging_x_offset` | double | -0.7 | staging pose 相对 dock pose 的前向（负方向）偏移（米）。 |
| `<dock_name>.staging_yaw_offset` | double | 0.0 | staging pose 相对 dock pose 的角度（rad）。若 `dock_direction` 设为 "backward"，该角度须与 dock pose 方向相反。但若启用 `rotate_to_dock`，该角度须与 dock pose 同向，因为机器人在检测后将旋转至 dock pose。 |
| `<dock_name>.use_battery_status` | bool | true | 是否使用 battery state 消息或 `isDocked()` 来判断 `isCharging()`。 |
| `<dock_name>.use_external_detection_pose` | bool | false | 是否使用外部检测话题获取 dock pose，或使用数据库中的 pose。 |
| `<dock_name>.detector_service_name` | string | "" | 可选的 `std_srvs/Trigger` 服务，在检测开始或停止时通过 `startDetectionProcess` / `stopDetectionProcess` 调用，若检测方法接受服务调用来启动与停止。 |
| `<dock_name>.detector_service_timeout` | double | 5.0 | 等待 `detector_service_name` 可用并响应的超时（秒）。 |
| `<dock_name>.subscribe_toggle` | bool | false | 为 true 时，仅在检测激活期间订阅 `detected_dock_pose`；否则保持持久订阅。 |
| `<dock_name>.external_detection_timeout` | double | 1.0 | 若最新检测更新未满足条件则失败的超时（秒）。 |
| `<dock_name>.external_detection_translation_x` | double | -0.20 | 相对检测 pose 的 docking pose X 偏移（米）。 |
| `<dock_name>.external_detection_translation_y` | double | 0.0 | 相对检测 pose 的 docking pose Y 偏移（米）。 |
| `<dock_name>.external_detection_rotation_yaw` | double | 0.0 | 相对检测 pose 的 docking pose 偏航角偏移（rad）。 |
| `<dock_name>.external_detection_rotation_pitch` | double | 1.57 | 相对检测 pose 的 docking pose 俯仰角偏移（rad）。 |
| `<dock_name>.external_detection_rotation_roll` | double | -1.57 | 相对检测 pose 的 docking pose 滚转角偏移（rad）。 |
| `<dock_name>.filter_coef` | double | 0.1 | dock 外部检测方法滤波算法系数。 |
| `<dock_name>.charging_threshold` | double | 0.5 | battery state 中电流超过此阈值时 `isCharging() = true`。 |
| `<dock_name>.use_stall_detection` | bool | false | 是否使用 stall 检测来判断 `isDocked()`，或使用位置阈值。 |
| `<dock_name>.stall_joint_names` | vector\<string\> | N/A | `joint_states` 话题中要跟踪的关节名称。 |
| `<dock_name>.stall_velocity_threshold` | double | 1.0 | 关节速度低于此值时触发 `isDocked() = true`。 |
| `<dock_name>.stall_effort_threshold` | double | 1.0 | joint state 中触发 `isDocked() = true` 的电流或电机力矩。 |
| `<dock_name>.docking_threshold` | double | 0.05 | 若不使用 stall 检测，到达 docking pose 时触发 `isDocked() = true` 的 pose 阈值。 |
| `<dock_name>.dock_direction` | string | "forward" | 机器人 docking 时是向前还是向后运动。这是已弃用 `dock_backwards` 参数的替代项。可选："forward" 或 "backward"。 |
| `<dock_name>.rotate_to_dock` | bool | false | 启用无需传感器即可在最终接近阶段进行 backward docking。启用后，机器人以传感器覆盖 dock 检测的正向姿态接近 staging pose；检测后，它旋转并仅使用初始检测 pose 进行航位推算后退至 dock。在 undocking 阶段，机器人将前进至 staging pose，然后旋转至原始航向。若反向传感器可用，也可与反向传感器检测配合使用。 |

> **注意**
>
> 外部检测旋转角度已配置为可与 image_proc 与 isaac_ros 中的 Apriltag 检测器开箱即用。
>
> 该参数仅在 `dock_direction` 设为 "backward" 时有效。

## 示例（Example）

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
    odom_topic: "odom"
    odom_duration: 0.3
    dock_backwards: false  # Deprecated, use dock_direction in plugin
    dock_prestaging_tolerance: 0.5
    introspection_mode: "disabled"

    # Types of docks
    dock_plugins: ['nova_carter_dock']
    nova_carter_dock:
      plugin: 'opennav_docking::SimpleChargingDock'  # Also 'opennav_docking::SimpleNonChargingDock'
      docking_threshold: 0.05
      staging_x_offset: -0.7
      use_external_detection_pose: true
      detector_service_name: '/detector/toggle'
      detector_service_timeout: 5.0
      subscribe_toggle: true
      use_battery_status: false # true
      use_stall_detection: false
      rotate_to_dock: false

      external_detection_timeout: 1.0
      external_detection_translation_x: -0.18
      external_detection_translation_y: 0.0
      external_detection_rotation_roll: -1.57
      external_detection_rotation_pitch: -1.57
      external_detection_rotation_yaw: 0.0
      filter_coef: 0.1
      dock_direction: "forward" # "backward"

    # Dock instances
    docks: ['home_dock']
    home_dock:
      type: 'nova_carter_dock'
      frame: map
      pose: [0.0, 0.0, 0.0]
      id: 'c67f50cb-e152-4720-85cc-5eb20bd85ce8'

    controller:
      k_phi: 3.0
      k_delta: 2.0
      v_linear_min: 0.15
      v_linear_max: 0.15
      v_angular_max: 0.75
      slowdown_radius: 0.25
      deceleration_max: 2.5
      rotate_to_heading_angular_vel: 1.0
      rotate_to_heading_max_angular_accel: 3.2
      use_collision_detection: true
      costmap_topic: "local_costmap/costmap_raw"
      footprint_topic: "local_costmap/published_footprint"
      transform_tolerance: 0.1
      projection_time: 1.0
      simulation_time_step: 0.1
      dock_collision_threshold: 0.3

```

---

返回 [Configuration Guide](../index.md)
