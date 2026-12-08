# 使用 Collision Monitor

> 原文：[Using Collision Monitor](https://docs.nav2.org/tutorials/docs/using_collision_monitor.html)  
> 所属：[General Tutorials](../index.md)

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_collision_monitor/assets/collision_monitor.gif" alt="collision_monitor.gif" width="800">

## 概述

本教程说明如何在 Nav2 栈中使用 Collision Monitor。完成本教程后，你可按自己的环境与需求进行配置。

## 要求

假定已安装或在本地构建 ROS 2 及 Nav2 相关包。请确保 Nav2 项目已在本地完成构建，步骤见 [Build and Install](https://docs.nav2.org/development_guides/build_docs/index.html#build-instructions)。

## 配置 Collision Monitor

Collision Monitor 节点有独立的 `collision_monitor_node.launch.py` 启动文件，并在 `collision_monitor_params.yaml` 中提供演示用预设参数；实际使用时也可方便地将其加入 Nav2 主启动文件。

演示中将创建两个形状——机器人前方的一个较小停止区与一个较大的减速包围盒：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_collision_monitor/assets/polygons.png" alt="polygons.png" width="800">

若减速框内出现超过 3 个点，机器人速度将降至原值的 `30%`。当障碍物与机器人距离过近时，内部停止区会生效。

在此配置下，须将下列内容加入 `collision_monitor_params.yaml`。停止框名为 `PolygonStop`，减速包围盒名为 `PolygonSlow`：

```
polygons: ["PolygonStop", "PolygonSlow"]
PolygonStop:
  type: "polygon"
  points: "[[0.4, 0.3], [0.4, -0.3], [0.0, -0.3], [0.0, 0.3]]"
  action_type: "stop"
  min_points: 4  # max_points: 3 for Humble
  visualize: True
  polygon_pub_topic: "polygon_stop"
PolygonSlow:
  type: "polygon"
  points: "[[0.6, 0.4], [0.6, -0.4], [0.0, -0.4], [0.0, 0.4]]"
  action_type: "slowdown"
  min_points: 4  # max_points: 3 for Humble
  slowdown_ratio: 0.3
  visualize: True
  polygon_pub_topic: "polygon_slowdown"

```

> **注意**  
> 也可使用圆形代替多边形，例如全向机器人可能从任意方向发生碰撞。但为教程需要，此处聚焦多边形。同样，Approach 模型不在本教程范围内。这两种情况均可通过 [Collision Monitor 配置指南](https://docs.nav2.org/configuration/packages/configuring-collision-monitor.html#configuring-collision-monitor) 轻松启用。

> **注意**  
> 本教程中的多边形形状为静态设置。也可通过包含多边形顶点或 footprint 的话题消息动态调整。更多信息请参阅配置指南。

要使配置生效，至少须添加一个数据源。本演示使用激光扫描（也支持 `PointCloud2` 以及 Range/Sonar/IR 传感器），在 Collision Monitor 节点中配置如下：

```
observation_sources: ["scan"]
scan:
  type: "scan"
  topic: "scan"

```

请将话题名、frame ID 与超时设置为与默认 Nav2 配置兼容。此情况下，完整的 `nav2_collision_monitor/params/collision_monitor_params.yaml` 如下：

```
collision_monitor:
  ros__parameters:
    enabled: True
    base_frame_id: "base_footprint"
    odom_frame_id: "odom"
    cmd_vel_in_topic: "cmd_vel_smoothed"
    cmd_vel_out_topic: "cmd_vel"
    transform_tolerance: 0.5
    source_timeout: 5.0
    stop_pub_timeout: 2.0
    enable_stamped_cmd_vel: True # False for Jazzy or older by default
    polygons: ["PolygonStop", "PolygonSlow"]
    PolygonStop:
      type: "polygon"
      points: "[[0.4, 0.3], [0.4, -0.3], [0.0, -0.3], [0.0, 0.3]]"
      action_type: "stop"
      min_points: 4  # max_points: 3 for Humble
      visualize: True
      polygon_pub_topic: "polygon_stop"
    PolygonSlow:
      type: "polygon"
      points: "[[0.6, 0.4], [0.6, -0.4], [0.0, -0.4], [0.0, 0.4]]"
      action_type: "slowdown"
      min_points: 4  # max_points: 3 for Humble
      slowdown_ratio: 0.3
      visualize: True
      polygon_pub_topic: "polygon_slowdown"
    observation_sources: ["scan"]
    scan:
      type: "scan"
      topic: "scan"

```

## 使用 VelocityPolygon 配置 Collision Monitor

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_collision_monitor/assets/dexory_velocity_polygon.gif" alt="dexory_velocity_polygon.gif" width="800">

本部分将 Collision Monitor 配置为对 `stop` 动作使用 `VelocityPolygon` 类型。`VelocityPolygon` 允许用户设置多个多边形以覆盖机器人速度限制范围。例如，可为旋转、前进或后退分别配置不同多边形。Collision Monitor 会根据机器人当前速度与各子多边形比较，选择用于碰撞检测的合适多边形。

配置 `VelocityPolygon` 类型 Collision Monitor 的一般步骤：

- 将 `VelocityPolygon` 加入 `polygons` 参数列表
- 配置 `VelocityPolygon`
- 指定多边形的 `holonomic` 属性（默认为 `false`）
- 在 `velocity_polygons` 列表中先添加 `stopped` 子多边形，以覆盖机器人速度限制的全范围
- 在 `velocity_polygons` 列表前部添加更多子多边形，覆盖各类运动（如旋转、前进、后退）的速度范围

本例考虑非全向机器人，线速度限制为 `-1.0` 至 `1.0` m/s，角速度限制为 `-1.0` 至 `1.0` rad/s。子多边形的 `linear_min` 与 `linear_max` 应设为机器人线速度限制，`theta_min` 与 `theta_max` 应设为角速度限制。

下面使用 4 个子多边形覆盖机器人速度全范围的配置示例：

```
polygons: ["VelocityPolygonStop"]
VelocityPolygonStop:
  type: "velocity_polygon"
  action_type: "stop"
  min_points: 6
  visualize: True
  enabled: True
  polygon_pub_topic: "velocity_polygon_stop"
  velocity_polygons: ["rotation", "translation_forward", "translation_backward", "stopped"]
  holonomic: false
  rotation:
    points: "[[0.3, 0.3], [0.3, -0.3], [-0.3, -0.3], [-0.3, 0.3]]"
    linear_min: 0.0
    linear_max: 0.05
    theta_min: -1.0
    theta_max: 1.0
  translation_forward:
    points: "[[0.35, 0.3], [0.35, -0.3], [-0.2, -0.3], [-0.2, 0.3]]"
    linear_min: 0.0
    linear_max: 1.0
    theta_min: -1.0
    theta_max: 1.0
  translation_backward:
    points: "[[0.2, 0.3], [0.2, -0.3], [-0.35, -0.3], [-0.35, 0.3]]"
    linear_min: -1.0
    linear_max: 0.0
    theta_min: -1.0
    theta_max: 1.0
  # This is the last polygon to be checked, it should cover the entire range of robot's velocities
  # It is used as the stopped polygon when the robot is not moving and as a fallback if the velocity
  # is not covered by any of the other sub-polygons
  stopped:
    points: "[[0.25, 0.25], [0.25, -0.25], [-0.25, -0.25], [-0.25, 0.25]]"
    linear_min: -1.0
    linear_max: 1.0
    theta_min: -1.0
    theta_max: 1.0

```

> **注意**  
> 建议在 `velocity_polygons` 列表末尾包含 `stopped` 子多边形，以覆盖机器人速度限制的全范围。当速度不在任何子多边形范围内时，Collision Monitor 会记录警告并继续使用先前匹配的多边形。

> **注意**  
> 当速度被多个子多边形覆盖时，将使用列表中第一个匹配的子多边形。

**全向机器人：**

对全向机器人，应将 `holonomic` 设为 `true`。此时 `linear_min` 与 `linear_max` 应覆盖机器人合速度大小的限制（仅使用非负值），`theta_min` 与 `theta_max` 覆盖角速度限制。另有 `direction_start_angle` 与 `direction_end_angle` 两个参数，用于指定合速度方向。覆盖的方向始终从 `direction_start_angle` 到 `direction_end_angle` 逆时针方向。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_collision_monitor/assets/holonomic_direction.png" alt="holonomic_direction.png" width="800">

下面展示覆盖多个合速度方向的常见全向机器人配置：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_collision_monitor/assets/holonomic_examples.png" alt="holonomic_examples1.png" width="800">

```
collision_monitor:
  ros__parameters:
    base_frame_id: "base_footprint"
    odom_frame_id: "odom"
    cmd_vel_in_topic: "cmd_vel_smoothed"
    cmd_vel_out_topic: "nav_vel"
    state_topic: "collision_monitor_state"
    transform_tolerance: 0.3
    source_timeout: 1.0
    base_shift_correction: True
    stop_pub_timeout: 2.0
    holonomic: true       # Set to true for holonomic robots

    polygons: ["VelocityPolygonSlow"]

    VelocityPolygonSlow:
      type: "velocity_polygon"
      action_type: "slowdown"
      slowdown_ratio: 0.5
      holonomic: true
      visualize: True
      enabled: True
      velocity_polygons: [
        "forward", "forward_left", "left", "backward_left",
        "backward", "backward_right", "right", "forward_right",
        "stopped"
      ]

      forward:
        points: "[[0.6, 0.4], [0.6, -0.4], [-0.3, -0.4], [-0.3, 0.4]]"
        linear_min: 0.05
        linear_max: 1.0
        direction_start_angle: -0.785   # -0.25pi
        direction_end_angle: 0.785      # 0.25pi
        theta_min: -1.0
        theta_max: 1.0

      forward_left:
        points: "[[0.55, 0.55], [0.55, -0.3], [-0.3, -0.3], [-0.3, 0.55]]"
        linear_min: 0.05
        linear_max: 1.0
        direction_start_angle: 0.0      # 0.0pi
        direction_end_angle: 1.571      # 0.5pi
        theta_min: -1.0
        theta_max: 1.0

      left:
        points: "[[0.4, 0.6], [0.4, -0.4], [-0.4, -0.4], [-0.4, 0.6]]"
        linear_min: 0.05
        linear_max: 1.0
        direction_start_angle: 0.785     # 0.25pi
        direction_end_angle: 2.356       # 0.75pi
        theta_min: -1.0
        theta_max: 1.0

      backward_left:
        points: "[[0.3, 0.55], [0.3, -0.3], [-0.55, -0.3], [-0.55, 0.55]]"
        linear_min: 0.05
        linear_max: 1.0
        direction_start_angle: -3.1415   # -pi
        direction_end_angle: -1.571      # -0.5pi
        theta_min: -1.0
        theta_max: 1.0

      backward:
        points: "[[0.3, 0.4], [0.3, -0.4], [-0.6, -0.4], [-0.6, 0.4]]"
        linear_min: 0.05
        linear_max: 1.0
        direction_start_angle: 2.356     # 0.75pi
        direction_end_angle: -2.356      # -0.75pi
        theta_min: -1.0
        theta_max: 1.0

      backward_right:
        points: "[[0.3, 0.3], [0.3, -0.55], [-0.55, -0.55], [-0.55, 0.3]]"
        linear_min: 0.05
        linear_max: 1.0
        direction_start_angle: 1.571     # 0.5pi
        direction_end_angle: 3.1415      # pi
        theta_min: -1.0
        theta_max: 1.0

      right:
        points: "[[0.4, 0.4], [0.4, -0.6], [-0.4, -0.6], [-0.4, 0.4]]"
        linear_min: 0.05
        linear_max: 1.0
        direction_start_angle: -2.356    # -0.75pi
        direction_end_angle: -0.785      # -0.25pi
        theta_min: -1.0
        theta_max: 1.0

      forward_right:
        points: "[[0.55, 0.3], [0.55, -0.55], [-0.3, -0.55], [-0.3, 0.3]]"
        linear_min: 0.05
        linear_max: 1.0
        direction_start_angle: -1.571   # -0.5pi
        direction_end_angle: 0.0        # 0.0pi
        theta_min: -1.0
        theta_max: 1.0

      # Stopped
      stopped:
        points: "[[0.4, 0.4], [0.4, -0.4], [-0.4, -0.4], [-0.4, 0.4]]"
        linear_min: 0.0
        linear_max: 0.05
        direction_start_angle: -3.1415
        direction_end_angle: 3.1415
        theta_min: -1.0
        theta_max: 1.0

```

## 准备 Nav2 栈

Collision Monitor 设计为在 Nav2 下方作为独立安全节点运行。它过滤来自控制器的 `cmd_vel` 消息以避免潜在碰撞。若没有触发相应区域，则直接使用 `cmd_vel` 消息；否则按配置缩放或停止。

默认情况下，Collision Monitor 配置为与 Nav2 bringup 包配合使用，与 `navigation_launch.py` 启动文件并行运行。为与 Velocity Smoother 正确配合，须在 `navigation_launch.py` bringup 脚本中移除 Velocity Smoother 对 `cmd_vel_smoothed` 的重映射，如下所示。这样 Velocity Smoother 的输出话题保持不变，作为新加入的 Collision Monitor 的输入：

```
Node(
    package='nav2_velocity_smoother',
    executable='velocity_smoother',
    name='velocity_smoother',
    output='screen',
    respawn=use_respawn,
    respawn_delay=2.0,
    parameters=[configured_params],
    arguments=['--ros-args', '--log-level', log_level],
    remappings=remappings +
-           [('cmd_vel', 'cmd_vel_nav'), ('cmd_vel_smoothed', 'cmd_vel')]),
+           [('cmd_vel', 'cmd_vel_nav')]),
...
ComposableNode(
    package='nav2_velocity_smoother',
    plugin='nav2_velocity_smoother::VelocitySmoother',
    name='velocity_smoother',
    parameters=[configured_params],
    remappings=remappings +
-              [('cmd_vel', 'cmd_vel_nav'), ('cmd_vel_smoothed', 'cmd_vel')]),
+              [('cmd_vel', 'cmd_vel_nav')]),

```

若修改了 Collision Monitor 默认的 `cmd_vel_in_topic` 与 `cmd_vel_out_topic` 配置，请确保 Velocity Smoother 的默认输出话题 `cmd_vel_smoothed` 与 Collision Monitor 节点的输入速度参数 `cmd_vel_in_topic` 一致，且输出速度参数 `cmd_vel_out_topic` 为实际的 `cmd_vel`，以完成替换。

> **注意**  
> Collision Monitor 作为安全节点，必须是速度消息后处理链的最后一环，即发布到 `cmd_vel` 话题的节点。它可放在平滑速度之后（如本演示），或放在 Controller Server 的非平滑速度之后（例如未启用 Velocity Smoother），或放在自定义配置中生成最终速度的其他模块之后。因此，在任何自定义 Nav2 启动配置中，最后发布到 `cmd_vel` 的节点应重映射为发布到 Collision Monitor 由 `cmd_vel_in_topic` ROS 参数配置的输入话题（默认为 `cmd_vel_smoothed`）。

## 演示运行

Collision Monitor 节点调参并完成 `cmd_vel` 话题调整后，即可运行。按 [Getting Started](https://docs.nav2.org/getting_started/index.html#getting-started) 启动 Nav2 栈：

```
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False

```

在另一终端使用其 launch 文件启动 Collision Monitor 节点：

```
ros2 launch nav2_collision_monitor collision_monitor_node.launch.py

```

由于 `PolygonStop` 与 `PolygonSlow` 多边形各有发布者，可将其加入可视化，如下所示：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_collision_monitor/assets/polygons_visualization.png" alt="polygons_visualization.png" width="800">

设置初始位姿并在地图上设定 Nav2 目标。机器人将开始移动，在障碍物附近减速，并在过近时停止：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/using_collision_monitor/assets/collision.png" alt="collision.png" width="800">
