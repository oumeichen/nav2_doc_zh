# 使用矢量对象进行导航

> 原文：[Navigating with Vector Objects](https://docs.nav2.org/tutorials/docs/navigation2_with_vector_objects.html)  
> 所属：[General Tutorials](../index.md)

## 目录

- [概述](#概述)
- [环境要求](#环境要求)
- [配置 Vector Object Server](#配置-vector-object-server)
- [准备 Nav2 栈](#准备-nav2-栈)
- [演示执行](#演示执行)
- [使用矢量对象](#使用矢量对象)

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_vector_objects/assets/vector_objects_demo.gif" alt="vector_objects_demo.gif" width="800">

## 概述

本教程展示如何在栅格 costmap 中添加矢量对象进行导航。矢量对象可用于多种用途，例如以编程方式生成完整的占用栅格导航地图、在现有地图上添加虚拟静态/动态障碍物，或像 [Costmap Filters](https://docs.nav2.org/migration/Foxy.html#costmap-filters) 对栅格地图所做的那样，但在矢量（多边形或形状）基础上而非标注地图大小的掩码。

在本教程中，添加的矢量对象将使用 Keepout Filter 在 costmap 中作为障碍物处理。为此，我们需要准备启用 Keepout Filter 的 Nav2 栈，以及发布栅格化矢量对象作为 Keepout Filter 输入掩码的 `OccupancyGrid` 地图的 Vector Object Server。其他用例使用类似原理，完成本教程后可轻松适配。

> **注意**  
> 与 Keepout Filter 配合使用是添加虚拟障碍物或从 costmap 中移除某些区域的良好选择。然而，Vector Object Server 并不限于此应用。它可以与不同的 Costmap Filter 配合用于其他用例，甚至完全不同的应用。例如，表示多边形速度限制区域、使用 Binary Filter 关闭摄像头的多边形定义房间，或使用自定义空间/多边形应用。

## 环境要求

假设已安装或本地构建了 ROS 2 和 Nav2 依赖包。请按照 [Build and Install](../../development-guides/01_build_and_install/index.md) 中的说明操作。为最好地理解 Keepout Filter 的工作原理（当前配置的一部分），也建议先完成 [Navigating with Keepout Zones](13_navigation2_with_keepout_filter.md) 教程。

## 配置 Vector Object Server

Vector Object Server 有自己的 `vector_object_server.launch.py` launch 文件和 `vector_object_server_params.yaml` 文件中的预设参数用于演示，但在实际使用中将其添加到 Nav2 主 launch 文件也很简单。

本教程重点介绍如何利用简单设置在 costmap 上添加虚拟障碍物。为演示目的，让我们指定两个障碍物形状：三角形多边形和填充「occupied」值的圆形，以防止机器人穿过它们。多边形和圆形的 YAML 部分如下：

```
shapes: ["Poly", "Circle"]
Poly:
  type: "polygon"
  frame_id: "map"
  closed: True
  value: 100
  points: [0.3, 0.5, -0.4, 1.2, -0.4, -0.2]
Circle:
  type: "circle"
  frame_id: "map"
  fill: True
  value: 100
  center: [1.5, 0.5]
  radius: 0.7
```

其中三角形多边形由 `{0.3, 0.5}、{-0.4, 1.2}、{-0.4, -0.2}` 三个点定义，圆心在 `map` 坐标系中为 `{1.5, 0.5}`，半径为 `0.7` 米。多边形的 `closed` 为 true 和圆的 `fill` 表示两个形状都将用指定的 `value` 填充。该值等于 `100`，在 OccupancyGrid 格式中表示「occupied」。

> **注意**  
> 矢量对象的坐标系与地图的全局坐标系相同。为简化起见，选择了静态地图对象。然而，可以将形状指定为与全局地图不同的任何坐标系。对于这种情况，Vector Object Server 将使用动态输出地图处理和发布，适用于移动对象。

> **注意**  
> 每个形状通过 UUID 寻址，可以字符串格式手动指定。在演示中，跳过了在参数中指定形状的 UUID，因此 Vector Object Server 将为每个形状自动生成 UUID。稍后可通过调用 `GetShapes.srv` 服务获取 UUID 列表。

Costmap Filter 需要与 filter mask（栅格化矢量形状的地图）一起发布 `CostmapFilterInfo.msg` 消息。Costmap Filter Info 消息由 Costmap Filter Info server 发布，该 server 也由 `vector_object_server.launch.py` 脚本启动。

演示的完整 `vector_object_server_params.yaml` YAML 文件如下：

```
vector_object_server:
  ros__parameters:
    map_topic: "vo_map"
    global_frame_id: "map"
    resolution: 0.05
    default_value: -1
    overlay_type: 0
    update_frequency: 1.0
    transform_tolerance: 0.1
    shapes: ["Poly", "Circle"]
    Poly:
      type: "polygon"
      frame_id: "map"
      closed: True
      value: 100
      points: [0.3, 0.5, -0.4, 1.2, -0.4, -0.2]
    Circle:
      type: "circle"
      frame_id: "map"
      fill: True
      value: 100
      center: [1.5, 0.5]
      radius: 0.7
costmap_filter_info_server:
  ros__parameters:
    type: 0
    filter_info_topic: "vo_costmap_filter_info"
    mask_topic: "vo_map"
    base: 0.0
    multiplier: 1.0
```

有关每个 Vector Object Server 参数及其工作原理的更多详细信息，请参阅 [Vector Object Server](https://docs.nav2.org/configuration/packages/map_server/configuring-vector-object-server.html) 配置指南页面。Costmap Filter Info server 参数说明请参阅 [Costmap Filter Info Server](https://docs.nav2.org/configuration/packages/map_server/configuring-costmap-filter-info-server.html) 页面。

配置 Vector Objects 和 Costmap Filters Info server 后，通过以下命令启动它们。机器人应绕过矢量障碍物。为演示目的，避免路径规划穿过它们即可。

```
ros2 launch nav2_map_server vector_object_server.launch.py
```

## 准备 Nav2 栈

Vector Object Server 将形状放入 OccupancyGrid 地图并在 topic 中发布，该 topic 用作 Nav2 中已启用的 Keepout Filter 的输入掩码。在 Nav2 栈中启用 Keepout Filter 的原理与 [Navigating with Keepout Zones](13_navigation2_with_keepout_filter.md) 教程中描述的类似。由于矢量对象在全局 costmap 中启用，名为「vector_object_layer」的 Keepout Filter 应按如下方式添加到 `nav2_params.yaml` 标准 Nav2 配置的全局 costmap 部分：

```
global_costmap:
  ros__parameters:
    plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
    filters: ["keepout_filter", "speed_filter", "vector_object_layer"]
    ...
    vector_object_layer:
      plugin: "nav2_costmap_2d::KeepoutFilter"
      enabled: True
      filter_info_topic: "vo_costmap_filter_info"
```

## 演示执行

启动 Vector Object Server 并为全局 costmap 启用 Vector Object 图层后，按照 [Getting Started](../../getting-started/index.md) 中的说明运行 Nav2 栈：

```
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False
```

我们使用 composable nodes 技术，因此在运行 Vector Object Server 的控制台中应出现以下消息：

```
[leha@leha-PC nav2_ws]$ ros2 launch nav2_map_server vector_object_server.launch.py
[INFO] [launch]: All log files can be found below /home/leha/.ros/log/2023-11-24-13-18-42-257011-leha-PC-18207
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [launch_ros.actions.load_composable_nodes]: Loaded node '/lifecycle_manager_vo_server' in container 'nav2_container'
[INFO] [launch_ros.actions.load_composable_nodes]: Loaded node '/vector_object_server' in container 'nav2_container'
[INFO] [launch_ros.actions.load_composable_nodes]: Loaded node '/costmap_filter_info_server' in container 'nav2_container'
```

最后几行表示所有三个节点：Vector Object Server、Costmap Filter Info server 以及管理它们的 Lifecycle Manager，都已成功加载到 Nav2 容器 `nav2_container` 中。

设置机器人初始位姿，并检查矢量对象是否出现在全局 costmap 上：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_vector_objects/assets/vector_objects_on_costmap.png" alt="vector_objects_on_costmap.png" width="800">

与 Keepout Filter 一样，机器人会将矢量对象视为 costmap 上的障碍物并避开它们：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_vector_objects/assets/vector_objects_avoidance.png" alt="vector_objects_avoidance.png" width="800">

## 使用矢量对象

运行期间，可以更改、添加或删除矢量对象。让我们将三角形形状更改为条形。

如上所述，每个形状由其 UUID 处理，若未在参数中明确指定，则由 Vector Object Server 生成。要获取形状的 UUID，从控制台运行 `GetShapes.srv` 服务请求：

```
ros2 service call /vector_object_server/get_shapes nav2_msgs/srv/GetShapes
```

预期输出如下：

```
requester: making request: nav2_msgs.srv.GetShapes_Request()

response:
nav2_msgs.srv.GetShapes_Response(circles=[nav2_msgs.msg.CircleObject(header=std_msgs.msg.Header(stamp=builtin_interfaces.msg.Time(sec=0, nanosec=0), frame_id='map'), uuid=unique_identifier_msgs.msg.UUID(uuid=array([73, 141, 241, 249, 116, 24, 69, 81, 178, 153, 159, 19, 245, 152, 28, 29], dtype=uint8)), center=geometry_msgs.msg.Point32(x=1.5, y=0.5, z=0.0), radius=0.699999988079071, fill=True, value=100)], polygons=[nav2_msgs.msg.PolygonObject(header=std_msgs.msg.Header(stamp=builtin_interfaces.msg.Time(sec=0, nanosec=0), frame_id='map'), uuid=unique_identifier_msgs.msg.UUID(uuid=array([153, 128, 30, 121, 241, 60, 76, 15, 140, 187, 58, 60, 164, 241, 97, 39], dtype=uint8)), points=[geometry_msgs.msg.Point32(x=0.30000001192092896, y=0.5, z=0.0), geometry_msgs.msg.Point32(x=-0.4000000059604645, y=1.2000000476837158, z=0.0), geometry_msgs.msg.Point32(x=-0.4000000059604645, y=-0.20000000298023224, z=0.0)], closed=True, value=100)])
```

在本例中，三角形多边形的 UUID 为 `[153, 128, 30, 121, 241, 60, 76, 15, 140, 187, 58, 60, 164, 241, 97, 39]`。

调用 `AddShapes.srv` 服务时，若未指定 UUID 或给定的 UUID 未找到，将添加新形状。若 UUID 已存在，则更新该形状。将三角形更改为 4 个点的条形多边形。使用获取的 UUID 调用以下服务请求：

```
ros2 service call /vector_object_server/add_shapes nav2_msgs/srv/AddShapes "polygons: [{points: [{x: 0.0, y: 1.0}, {x: -0.5, y: 1.0}, {x: -0.5, y: 0.0}, {x: 0.0, y: 0.0}], closed: true, value: 100, uuid: {uuid: [153, 128, 30, 121, 241, 60, 76, 15, 140, 187, 58, 60, 164, 241, 97, 39]}}]"
```

Vector Object Server 中的多边形形状将被更改，`vo_map` 将更新，生成的 costmap 如下所示——三角形障碍物已更新为条形：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_vector_objects/assets/vector_objects_updated.png" alt="vector_objects_updated.png" width="800">

最后，从地图中移除所有形状。要移除任何现有形状，支持 `RemoveShapes.srv` 服务。它有一个 UUID 数组来指定要移除的形状，或仅使用 `all_objects` 选项一次性移除所有形状。让我们使用后一种方式：

```
ros2 service call /vector_object_server/remove_shapes nav2_msgs/srv/RemoveShapes "all_objects: true"
```

结果，所有矢量形状从全局 costmap 中消失：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_vector_objects/assets/vector_objects_removed.png" alt="vector_objects_removed.png" width="800">
