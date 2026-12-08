# Kilted to L-turtle（从 Kilted 到 L-turtle）

> 原文：[migration/Kilted.html](https://docs.nav2.org/migration/Kilted.html)

从 ROS 2 Kilted 迁移到 L-Turtle 时，还引入了许多稳定性改进，此处不再逐一说明。

## 新的 Nav2 ROS Common 与 Nav2 Lifecycle Node

自 Lyrical 起，新增了 `nav2_ros_common` 包，其中包含一组 Nav2 与 ROS 2 工具、包装器及覆盖实现，以便以标准化、可控的方式在 Nav2 中使用 ROS 2。
该包吸收了 `nav2_util` 中的既有能力（如 `LifecycleNode` 与 `SimpleActionServer`），并进一步将所有 ROS 2 接口包装为 `nav2::` 命名空间下的 Nav2 变体。
新的 `nav2::LifecycleNode` 工厂成员（`create_client`、`create_service`、`create_publisher`、`create_subscriber`、`create_action_server` 与 `create_action_client`）现在返回这些 Nav2 对象。
若自定义插件、Task Server 或其他 Nav2 风格/应用组件希望使用 Nav2 工具，则需要进行相应迁移。
此外，该包还提供一组可在整个栈中全局使用的 QoS 配置文件，使开发者能完全控制系统 QoS 设置，并可在单一位置更新或测试不同配置并全局应用。

此项工作的动机，是需要为接口设置某些全局配置，例如通过运行时参数为发布者与订阅者启用 QoS 覆盖，以及启用 Action 与 Service 内省（introspection）。
这也使我们能够在整个代码库中添加此前难以实现的额外配置、追踪、高级特性与包装器。

期望所有 Nav2 节点与包全局使用本包中的工具，以保持一致并避免代码重复。
生命周期节点包含用于订阅、发布、客户端与服务器的工厂，返回本包中的 Nav2 对象而非 ROS 2 基类，作为常见样板配置与能力的抽象层。
工厂列表如下：

- create_client –> nav2::ServiceClient
- create_service –> nav2::ServiceServer
- create_publisher –> nav2::Publisher
- create_subscriber –> nav2::Subscriber
- create_action_server –> nav2::SimpleActionServer
- create_action_client –> nav2::ActionClient

[大规模迁移示例见此处](https://github.com/ros-navigation/navigation2/pull/5288)。

在大多数情况下，这些与先前的 `rclcpp` 版本非常相似。
若此前使用 `nav2_util` 版本，API 应大体相同，只是现在应通过 `create_*` 工厂构造，而非手动构造，以利用抽象配置设置及后续高级特性。
若有变更，通常是将 QoS 配置文件说明移至参数末尾（现为可选，默认 `nav2::qos::StandardTopicQoS` 配置：可靠、volatile、队列深度 10）。

- `nav2_util::LifecycleNode` 现为 `nav2::LifecycleNode`，除工厂及少量内部实现细节外基本相同。
- Service Client、Service Server 与 Simple Action Server 也移至 `nav2::` 命名空间，但不应直接访问。请使用 `nav2::LifecycleNode` 的 `create_*` 工厂，如 `create_action_server` 或 `create_action_client`。
- 现提供 `nav2::qos` 配置文件供代码库统一使用并便于后续修改：`nav2::qos::StandardTopicQoS`、`nav2::qos::LatchedPublisherQoS`、`nav2::qos::LatchedSubscriberQoS` 与 `nav2::qos::SensorDataQoS`。应使用这些配置而非 `rclcpp` 配置。
- `create_*` API 与默认 API 非常相似，略有不同：可选 QoS 配置说明位于必填信息之后。未指定时使用 StandardTopicQoS（可靠，队列大小 10）。仅在需要其他 QoS 类型时覆盖。避免使用 SystemDefaultsQoS。

### 插件迁移

所有插件现使用 `nav2::LifecycleNode`，而非 `rclcpp_lifecycle::LifecycleNode` 或 `nav2_util::LifecycleNode`。
从规划器、控制器到行为树节点，均需更新为新 API。
同样，对 `create_*` 工厂的调用在适用时将指向 Nav2 对象。
参见上文说明及下文从现有代码用法迁移到新版本的示例，以使用新特性与 API。

### Service Client 迁移

我们不再需要手动创建对象，也不应这样做，否则会绕过生命周期节点工厂所设置的内省及其他未来特性。
现在可由节点完成创建，无需再传入节点，也无需再以模板指定节点类型。
所有 Nav2 服务器应使用 `nav2::ServiceClient<T>`。

```
// If using rclcpp::Client<T> from previous create_client factor
main_client_ = node->create_client<SrvT>(main_srv_name_, rclcpp::SystemDefaultsQoS(), callback_group_);  // Type rclcpp:Client<T>

// If using nav2_util::ServiceClient<T> manually
main_client_ =
  std::make_shared<nav2_util::ServiceClient<SrvT>>(
  main_srv_name_,
  node,
  false /* Does not create and spin an internal executor*/);  // Type nav2_util::ServiceClient<T>

```

迁移为：

```
main_client_ = node->create_client<SrvT>(main_srv_name_, false  /* Does not create and spin an internal executor*/);  // Type nav2::ServiceClient<T>

```

若从 `rclcpp::Client<T>` 工厂迁移，请查看 `nav2::ServiceClient<T>` API 的特性，如 `invoke()`（使用给定节点或另一内部执行器包装异步调用与结果 spin）。
也可选择将 `async_send_request` 调用改为 `async_call`，并在应用代码中自行处理 future。
现支持通过 `introspection_mode` 参数启用 service introspection。

### Service Server 迁移

服务现应使用 `nav2::ServiceServer<T>`，而非 `rclcpp::Service<T>` 或 `nav2_util::ServiceServer<T>`。
工厂现可通过节点的 `create_service(...)` 获得，因此可用其创建 service server。
回调现应包含 `rmw_request_id_t` 头，因此有 3 个占位符而非 2 个：

```
// If using previous create_service factory
  service_ = node->create_service<std_srvs::srv::Trigger>(
    std::string(node->get_name()) + "/" + getName() + "/reroute",
    std::bind(
      &ReroutingService::serviceCb, this,
      std::placeholders::_1, std::placeholders::_2));  // type rclcpp::Service<T>

// If using nav2_util::ServiceServer<T> manually
  service_ = std::make_shared<nav2_util::ServiceServer<std_srvs::srv::Trigger,
      std::shared_ptr<rclcpp_lifecycle::LifecycleNode>>>(
    std::string(node->get_name()) + "/" + getName() + "/reroute",
    node,
    std::bind(
      &ReroutingService::serviceCb, this,
      std::placeholders::_1, std::placeholders::_2, std::placeholders::_3));  // type nav2_util::ServiceServer<T>

```

迁移为：

```
service_ = node->create_service<std_srvs::srv::Trigger>(
  std::string(node->get_name()) + "/" + getName() + "/reroute",
  std::bind(&ReroutingService::serviceCb, this,
      std::placeholders::_1, std::placeholders::_2, std::placeholders::_3));  // type nav2::ServiceServer<T>

```

由于操作方式与之前相同，通常无需其他更改。
现支持通过 `introspection_mode` 参数启用 service introspection。

### Action Server 迁移

现可使用节点工厂，且不再需要传入节点参数。
其他方面不变。
与 action server 类似，但配置了 action introspection 及基类 `rclcpp_action::Server<T>` 所不具备的其他特性。

```
compute_and_track_route_server_ = std::make_shared<ComputeAndTrackRouteServer>(
  node, "compute_and_track_route",
  std::bind(&RouteServer::computeAndTrackRoute, this),
  nullptr, std::chrono::milliseconds(500), true);  // Type nav2_util::SimpleActionServer<T>

```

迁移为：

```
compute_and_track_route_server_ = create_action_server<ComputeAndTrackRoute>(
  "compute_and_track_route",
  std::bind(&RouteServer::computeAndTrackRoute, this),
  nullptr, std::chrono::milliseconds(500), true);  // Type nav2::SimpleActionServer<T>

```

由于操作方式与之前相同，通常无需其他更改。
现支持通过 `introspection_mode` 参数启用 action 请求、反馈与结果 introspection。

### Action Client 迁移

现可使用 `create_action_client` 由节点创建 action client，无需提供全部节点接口。
与 action client 类似，但配置了 action introspection 及基类 `rclcpp_action::Client<T>` 所不具备的其他特性。

```
nav_to_pose_client_ = rclcpp_action::create_client<ClientT>(
  get_node_base_interface(),
  get_node_graph_interface(),
  get_node_logging_interface(),
  get_node_waitables_interface(),
  "navigate_to_pose", callback_group_);  // Type rclcpp_action::Client<T>

```

迁移为：

```
nav_to_pose_client_ = create_action_client<ClientT>(
  "navigate_to_pose", callback_group_);  // Type nav2::ActionClient<T>

```

由于操作方式与之前相同，通常无需其他更改。
现支持通过 `introspection_mode` 参数启用 action 请求、反馈与结果 introspection。

### Publisher / Subscriber 迁移

迁移时，Subscription 的参数顺序需变更，因为 QoS 配置现为可选。现为 `(topic, callback, QoS)`，QoS 默认为 StandardTopicQoS，目前与 `rclcpp::QoS` 相同。

显式指定 QoS 的 Publisher 无需更改；但若使用带 depth 的构造函数，现须显式指定策略。
二者现为 `nav2::Publisher` 与 `nav2::Subscription` 对象，目前仅为 `rclcpp` 与 `rclcpp_lifecycle` 版本的 typedef。
未来此处将添加更多特性（如订阅的生命周期支持），因此强烈建议在本迁移中将 `rclcpp::` 一并迁移为 `nav2::`，以便后续更新。

```
plan_publisher_ = create_publisher<nav_msgs::msg::Path>("plan", 1);
plan_publisher_ = create_publisher<nav_msgs::msg::Path>("plan", rclcpp::QoS(), callback_group);

data_sub_ = node->create_subscription<sensor_msgs::msg::Range>(
  source_topic, range_qos,
  std::bind(&Range::dataCallback, this, std::placeholders::_1));

```

迁移为：

```
plan_publisher_ = create_publisher<nav_msgs::msg::Path>("plan");  // No QoS is required if using the StandardTopicQoS, else it can be provided

data_sub_ = node->create_subscription<sensor_msgs::msg::Range>(
  source_topic,
  std::bind(&Range::dataCallback, this, std::placeholders::_1));  // QoS can be omitted if using StandardTopicQoS, else it can be provided last

```

由于操作方式与之前相同，通常无需其他更改。
现支持未来扩展（如生命周期订阅或额外包装 API），并支持通过 `allow_parameter_qos_overrides` 参数进行 QoS 覆盖。

## 移除参数 action_server_result_timeout

在 `rcl` 与 `rclcpp` 中解决提前移除 goal 的问题后，已从所有 action server 移除参数 `action_server_result_timeout`。
不再需要设置该参数。

## Dock 插件外部检测旋转

`Simple(Non)ChargingDock` dock 插件的外部检测旋转顺序已改为更自然的 Rx -> Ry -> Rz（此前为 Rz -> Rx -> Ry）。从实现角度看，`setEuler()` 调用已替换为 `setRPY()`。仅当以下情况时保留旧行为：

- `external_detection_rotation_yaw` 等于 0.0，或
- `external_detection_rotation_pitch` 与 `external_detection_rotation_roll` 均等于 0.0

与上述情况不同的非默认外部检测旋转需要相应调整。

## Dock 插件检测器控制

[PR #5218](https://github.com/ros-navigation/navigation2/pull/5218) 为 `opennav_docking` 新增按需检测器控制。`ChargingDock` 与 `NonChargingDock` 现提供纯虚函数 `startDetectionProcess` / `stopDetectionProcess`，docking server 在感知循环前后调用。

- 自定义 dock 插件必须实现新钩子（若无需额外操作则返回 `true`）。
- `Simple(Non)ChargingDock` 新增 `detector_service_name`、`detector_service_timeout` 与 `subscribe_toggle` 参数，以便仅在需要检测时触发检测器服务。
- 更新的参数参考与 YAML 示例见 [Docking Server 配置](https://docs.nav2.org/configuration/packages/configuring-docking-server.html#configuring-docking-server)。

## route_server 新增拐角平滑功能

在 [PR #5226](https://github.com/ros-navigation/navigation2/pull/5226) 中，`route_server` 新增了用平滑圆弧拼接两条连续边的功能。下图为两条连续边形成拐角、以半径 1 平滑的示例。红线为路线图的边，绿线为可供局部规划器使用的 resultant path。

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/smoothing.png" alt="smoothing.png" width="800">

新参数包括 `smooth_corners`（启用/禁用拐角平滑）与 `smoothing_radius`（指定拟合拐角的圆弧半径）。圆弧起点与终点的切线将与形成拐角的边的切线一致。若两条边基本共线，则不添加拐角圆弧，而使用常规线性插值。此外，若拐角圆弧所需的起点与终点长度超过边长，则不会添加拐角圆弧。

## 新增 NonblockingSequence 控制节点

在 [PR #5325](https://github.com/ros-navigation/navigation2/pull/5325) 中，新增了 Nav2 专用行为树控制节点。新的 `NonblockingSequence` 控制节点允许序列中每个子节点都被 tick，即使某个子节点返回 `RUNNING`。这样可防止长时间运行的子节点阻塞整个序列。

有关 `NonblockingSequence` 的更多细节，请参阅 [Nav2 专用节点概览](https://docs.nav2.org/behavior_trees/overview/nav2_specific_nodes.html) 与 [NonblockingSequence 配置指南](https://docs.nav2.org/configuration/packages/bt-plugins/controls/NonblockingSequence.html)。

## MPPI 最优轨迹验证器插件

MPPI 控制器现提供 `OptimalTrajectoryValidator` 插件，可用于验证输出轨迹是否可执行。
可用于检查碰撞、与障碍物的裕度、与路径的距离、是否取得进展等。
默认使用 `DefaultOptimalTrajectoryValidator` 检查碰撞。
注意：运动学与动力学约束无需检查，因为 Optimizer 已确保满足这些约束。

## 新增 PersistentSequence 与 PauseResumeController 控制节点

在 [PR #5247](https://github.com/ros-navigation/navigation2/pull/5247) 中，新增两个 Nav2 专用行为树控制节点。

[PauseResumeController](https://docs.nav2.org/configuration/packages/bt-plugins/controls/PauseResumeController.html) 提供服务以暂停与恢复树的执行。与此相关，[PersistentSequence](https://docs.nav2.org/configuration/packages/bt-plugins/controls/PersistentSequence.html) 控制节点通过双向端口将子节点索引暴露给行为树，使恢复后可从暂停处继续序列。

## 使用 point_cloud_transport 的选项

在 [PR #5264](https://github.com/ros-navigation/navigation2/pull/5264) 中，新增了使用 [point_cloud_transport](https://github.com/ros-perception/point_cloud_transport) 的选项。
这可使用压缩库（如 Draco、Zstd、Zlib 等）传输 PointCloud，以减少网络流量并应对低带宽环境下的 DDS 限制。

默认值：

- `"raw"` — 使用 `sensor_msgs/msg/PointCloud2`，无压缩。

### 配置指南

若传感器已发布压缩流（例如 [Stereolabs ZED X 相机](https://www.stereolabs.com/docs/ros2/dds_and_network_tuning#use-compressed-topics)），可在接收点云传感器流的 costmap 层（即 obstacle、voxel）以及 collision monitor 中启用此选项。

costmap 层配置示例：

```
<costmap_layer>:
  observation_sources: pointcloud
  pointcloud:
    data_type: "PointCloud2"
    topic: /intel_realsense_r200_depth/points  # Change this to your topic
    transport_type: "raw"  # Change this to your compressed format (zlib, draco, zstd)

```

collision monitor 配置类似：

```
collision_monitor:
  ros__parameters:
    observation_sources: ["pointcloud"]
    pointcloud:
      type: "pointcloud"
      topic: /intel_realsense_r200_depth/points  # Change this to your topic
      transport_type: "raw"  # Change this to your compressed format (zlib, draco, zstd)

```

更多信息见 [Collision Monitor Node](https://docs.nav2.org/configuration/packages/collision_monitor/configuring-collision-monitor-node.html#configuring-collision-monitor-node) 中的 `transport_type`。

### 性能指标

以下为默认参数下不同 transport 类型的测得带宽值：

| Transport Type | Bandwidth (KB) |
| --- | --- |
| raw | 593.63 |
| draco | 443.28 |
| zstd | 64.33 |
| zlib | 121.95 |

## BT Navigator 私有 BlackBoard ID 参数

BT navigator 中用于指定行为树 blackboard 变量名的 `xx_blackboard_id` 参数已移至各自的 navigator，现须在对应 navigator 的命名空间下指定。

这些参数为：

NavigateToPose：

- `<navigate_to_pose_name>.goal_blackboard_id`
- `<navigate_to_pose_name>.path_blackboard_id`

NavigateThroughPoses：

- `<navigate_through_poses_name>.goals_blackboard_id`
- `<navigate_through_poses_name>.path_blackboard_id`
- `<navigate_through_poses_name>.waypoint_statuses_blackboard_id`

CoverageNavigator：

- `<coverage_navigator_name>.path_blackboard_id`
- `<coverage_navigator_name>.field_file_blackboard_id`
- `<coverage_navigator_name>.field_polygon_blackboard_id`
- `<coverage_navigator_name>.polygon_frame_blackboard_id`

示例：

```
bt_navigator:
  ros__parameters:
    other parameters: ....

    navigate_to_pose:
      plugin: "nav2_bt_navigator::NavigateToPoseNavigator"
      enable_groot_monitoring: false
      groot_server_port: 1667
      goal_blackboard_id: "goal"
      path_blackboard_id: "path"

    navigate_through_poses:
      plugin: "nav2_bt_navigator::NavigateThroughPosesNavigator"
      enable_groot_monitoring: false
      groot_server_port: 1669
      goals_blackboard_id: "goals"
      path_blackboard_id: "path"
      waypoint_statuses_blackboard_id: "waypoint_statuses"

    navigate_complete_coverage:
      plugin: "opennav_coverage_navigator/CoverageNavigator"
      path_blackboard_id: "path"
      field_file_blackboard_id: "field_filepath"
      field_polygon_blackboard_id: "field_polygon"
      polygon_frame_blackboard_id: "polygon_frame_id"

```

另见 [Behavior-Tree Navigator 配置](https://docs.nav2.org/configuration/packages/configuring-bt-navigator.html#configuring-bt-navigator)。

## 新增 BehaviorTree SubTrees 支持

BehaviorTree 引擎现支持从多个文件加载 SubTrees。
这可将行为树模块化为可在不同树间复用的较小组件。
.xml 文件应位于通过 `bt_search_directories` 参数设置的目录中。

接口还支持将所需行为树请求为文件路径或 ID。
要使用 ID 或多 SubTrees 特性，每个行为树须有其唯一 ID — 将 MainTree 替换为唯一 ID。

## Savitsky-Golay Smoother 自定义窗口大小与多项式阶数选项

在 [PR #5489](https://github.com/ros-navigation/navigation2/pull/5489) 中，新增了自定义窗口大小与多项式阶数的选项。
此前实现使用固定窗口大小 7 与多项式阶数 3。

默认值：

- window_size: 7
- poly_order: 3

## 栅格地图支持 Vector Objects

[PR #5479](https://github.com/ros-navigation/navigation2/pull/5479) 在 `nav2_map_server` 包中新增 Vector Object server。
它从输入参数读取 vector objects（多边形与折线链为 `PolygonObject.msg`；圆为 `CircleObject.msg`），通过服务调用（`AddShapes.srv` / `GetShapes.srv` / `RemoveShapes.srv`）处理，并最终输出到栅格 OccupancyGrid 地图。
该地图通常与 costmap 配合使用，作为 Costmap Filters 的输入 mask。
可覆盖如下用例：在地图上添加虚拟障碍物、动态物体仿真/高亮、隐藏某些区域或突出机器人部件、去除传感器噪声、在地图上涂黑区域、基于矢量添加 keep-out 或限速区域、合成测试等。

运行 Vector Object server 需提供新的 `vector_object_server.launch.py` launch 文件。[Navigating with Vector Objects 教程](https://docs.nav2.org/tutorials/docs/navigation2_with_vector_objects.html#navigation2-with-vector-objects) 说明如何启动 Vector Object server 并在栅格 costmap 中使用 vector objects 导航。
Vector Object server 参数设置见 [Vector Object Server 配置指南](https://docs.nav2.org/configuration/packages/map_server/configuring-vector-object-server.html#configuring-vector-object-server)。

## Collision Monitor 切换服务与 BT 插件

[PR #5493](https://github.com/ros-navigation/navigation2/pull/5493) 与 [PR #5532](https://github.com/ros-navigation/navigation2/pull/5532) 为 collision monitor 引入新的切换服务。
该服务可在保持 collision monitor 内传感器检查活跃的同时，启用或禁用所有 collision monitor 多边形。

服务使用新接口 `Toggle.srv` 定义：

```
bool enable
---
bool success
string message

```

若需要，该接口可在未来扩展。

还创建了对应的 Behavior Tree (BT) 插件以调用该服务。
插件基于 `BtServiceNode`，提供以下输入端口：

- `service_name`：切换服务名称
- `server_timeout`：服务调用超时
- `enable`：启用或禁用 collision monitor 的布尔标志

Behavior Tree XML 中的使用示例：

```
<ToggleCollisionMonitor enable="false" service_name="collision_monitor/toggle"/>

```

## Following Server

[PR #5565](https://github.com/ros-navigation/navigation2/pull/5565) 在 `opennav_following` 包中新增 Following Server。
Following Server 实现用于跟随动态物体或特定参考坐标系的服务器。
该服务器允许机器人跟随并保持与检测到的物体或特定坐标系的确定距离，使用基于 topic 的检测技术或坐标系跟踪。

Following Server 参数设置见 [Following Server 配置指南](https://docs.nav2.org/configuration/packages/configuring-following-server.html#configuring-following-server)。

Following Server 教程已更新。最新说明与示例见 [Dynamic Object Following](https://docs.nav2.org/tutorials/docs/navigation2_dynamic_point_following.html#navigation2-dynamic-point-following)。

## MPPI 开环模式选项

在 [PR #5617](https://github.com/ros-navigation/navigation2/pull/5617) 中，为 MPPI 新增开环选项。
现多一种选项：使用上次 command velocity 进行初始状态估计，而非 odometry。
在使用低加速度或轮式 odometry 延迟（电机响应差）导致 MPPI 初始状态估计问题时很有用。

默认值：

- open_loop: false

## Planner Server 部分路径

[PR #5687](https://github.com/ros-navigation/navigation2/pull/5687) 为 Planner Server 在 through poses 规划时支持输出部分路径。这是对现有“全有或全无”行为的替代：此前要么返回穿过所有 pose 的完整路径，要么因任一 pose 被障碍物阻挡而不返回路径。
部分路径输出默认仍禁用，可通过新的 `allow_partial_planning` 动态参数启用。

启用该特性时，`compute_path_through_poses` action server 的结果现将在 `last_reached_index` 字段中指示 goals 列表中最后到达的 pose。

## Rotation Shim Controller 主控制器参数命名空间

在 [PR #5654](https://github.com/ros-navigation/navigation2/pull/5654) 中，Rotation Shim Controller 内的主控制器参数引入了命名空间。
该变更通过将主控制器参数分组到其自身命名空间下，确保动态参数更新的正确处理。

之前：

```
plugin: "nav2_rotation_shim_controller::RotationShimController"
primary_controller: "nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController"
desired_linear_vel: 1.0
lookahead_dist: 0.6

```

之后：

```
plugin: "nav2_rotation_shim_controller::RotationShimController"
primary_controller:
  plugin: "nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController"
  desired_linear_vel: 1.0
  lookahead_dist: 0.6

```

## Collision Monitor 与 CollisionDetector 新增 CostmapSource 观测类型

在 [PR #5642](https://github.com/ros-navigation/navigation2/pull/5642) 中，Collision Monitor 与 Collision Detector 均新增 `CostmapSource` 观测类型，允许直接订阅 `nav2_msgs/msg/Costmap` 消息作为观测源。应谨慎使用该源。

## 使用隔离测试构建的选项

在 [PR #5516](https://github.com/ros-navigation/navigation2/pull/5516) 中，我们新增了使用隔离测试构建的选项。
这允许 `rmw_zenoh_cpp` 用户运行测试而无需在单独终端启动 Zenoh router。
可通过 `--cmake-args -DUSE_ISOLATED_TESTS=ON` 构建启用。

## RoundRobin wrap_around 参数

[PR #5308](https://github.com/ros-navigation/navigation2/pull/5308) 为 RoundRobin 行为树控制节点新增 `wrap_around` 参数。

该参数控制 RoundRobin 节点在最后一个子节点失败后是否回绕到第一个子节点：

- `wrap_around=false`（默认）：节点返回 FAILURE，而非回绕到第一个子节点
- `wrap_around=true`：节点回绕到第一个子节点并继续 round-robin 行为

> **重要**：默认行为已变更。此前 RoundRobin 总是回绕。现在默认为 `wrap_around=false`，意味着现有行为树将使用新的非回绕行为，除非显式配置。

该变更解决 RoundRobin 索引在 recovery 序列中与 RecoveryNode 重试计数器错位的问题，确保每个 recovery action 只执行一次。

```
<!-- New default behavior (no wrap-around) -->
<RoundRobin wrap_around="false">
    <Action_A/>
    <Action_B/>
    <Action_C/>
</RoundRobin>

<!-- Previous behavior (wrap-around) -->
<RoundRobin wrap_around="true">
    <Action_A/>
    <Action_B/>
    <Action_C/>
</RoundRobin>

```

有关 `RoundRobin` 的更多细节，请参阅 [RoundRobin 配置指南](https://docs.nav2.org/configuration/packages/bt-plugins/controls/RoundRobin.html)。

## Costmap 转换可配置内切障碍代价值

在 [PR #5781](https://github.com/ros-navigation/navigation2/pull/5781) 中，新增参数 `inscribed_obstacle_cost_value`，以修复 Costmap2DPublisher 将 INSCRIBED_INFLATED_OBSTACLE (253) 映射为 OccupancyGrid 值 99，但 StaticLayer 错误地将其转回 251 而非 253 的问题。

默认值：

- inscribed_obstacle_cost_value: 99

## Nav2 RViz 面板更新

在 [PR #5774](https://github.com/ros-navigation/navigation2/pull/5774) 中，Nav2 面板（`nav2_rviz_plugins`）已重新设计，以提供对导航请求的全面控制并统一 goal 管理工具。

主要改进：

- **Dynamic Behavior Tree (BT) Selection**：新增选择器以指定自定义 Behavior Tree XML 文件。可在运行时修改导航逻辑（如特定 recovery 行为），适用于 `NavigateToPose` 与 `NavigateThroughPoses` 请求。
- **Manual Coordinate Entry**：通过数值字段精确输入坐标 (X, Y, Theta) 与 frame_id，补充可视化工具。

UI 工作流现组织为两种主要导航模式：

- **Single-Goal Navigation (`NavigateToPose`)**：面向单个目标。可使用标准 “Nav2 Goal” 工具（在地图上点击）或在面板中手动输入精确坐标定义 goal。
- **Multiple-Goal Navigation (`NavigateThroughPoses`, `Waypoint Following`)**：面向 pose 序列执行。该模式使用 pose 累积模式在执行前构建并管理 goal 列表：
  - **List Building**：poses 可通过混合方式添加：使用 “Nav2 Goal” 工具、手动输入坐标或加载 YAML 文件。
  - **Editing**：列表完全可交互；用户可修改特定 pose 参数或从序列中移除单个 goal。
  - **Execution**：定义列表后，可通过 `NavigateThroughPoses` 或 `Waypoint Following` action 执行导航。

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/nav2_new_rviz_panel.gif" alt="nav2_new_rviz_panel.gif" width="800">

上图展示如何混合可视化 goal 设置与文件加载，为 NavigateThroughPoses 与 Waypoint Following action 配置多目标导航。

## Regulated Pure Pursuit Controller 新增 Dynamic Window Pure Pursuit 选项

在 [PR #5783](https://github.com/ros-navigation/navigation2/pull/5783) 中，Regulated Pure Pursuit 控制器新增启用 Dynamic Window Pure Pursuit (DWPP) 算法的选项。启用后，计算 command velocity 时会显式考虑速度与加速度约束。有关该特性的新参数，请参阅 Configuration Guide。

- Fumiya Ohnishi and Masaki Takahashi, [DWPP: Dynamic Window Pure Pursuit Considering Velocity and Acceleration Constraints](https://arxiv.org/abs/2601.15006). arXiv:2601.15006., 2026.

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/dwpp_comparison.gif" alt="dwpp_comparison.gif" width="800">

该特性更新了以下参数。`max_linear_vel`（已重命名）

| Type | Default |
| --- | --- |
| double | 0.5 |

**说明**

使用的最大线速度 (m/s)。此前名为 `desired_linear_vel`。

> **注意**：velocity smoother 会根据其自身的速度与加速度限制裁剪本控制器产生的 velocity command，然后再发布 cmd_vel。
> 因此，velocity smoother 参数 `max_velocity`、`min_velocity`、`max_accel` 与 `max_decel` 须设置为与本控制器对应的速度、加速度与减速度参数一致或更大的值。

## Bond 心跳周期默认值变更

在 L-turtle 中，所有 Nav2 生命周期节点（含 lifecycle manager）的 `bond_heartbeat_period` 参数默认值已从 `0.1` 增至 `0.25` 秒。该变更旨在减少计算开销，并在节点众多的系统中节省 CPU 资源。

**迁移说明**：若在配置中显式将 `bond_heartbeat_period` 设为 `0.1`，可移除该显式设置以使用新默认值，或显式设为 `0.25` 以明确该值。该值现也应在 lifecycle manager 节点中设置。

### 性能影响

下表展示将 bond heartbeat 周期从 0.1s 改为 0.25s 的性能影响：

| Bond Period (s) | Composed CPU | Single-Proc. CPU |
| --- | --- | --- |
| 0.1 | 140% | 13% |
| 0.2 | 110% | 10% |
| 0.25 | 100% | 9% |
| 0.5 | 85% | 8% |
| 1.0 | 80% | 8% |

> **注意**：此表数据应来自 issue #5784 评论。Composed CPU 为所有 Nav2 进程合计。

## Controller Server 集中 Path Handler 逻辑

[PR #5446](https://github.com/ros-navigation/navigation2/pull/5446) 将 path handling 逻辑集中到 controller server 内部。此前，每个 controller 插件都实现自己的版本。

通过该变更，用户现可在 controller server 中配置 path handler：

```
PathHandler:
  plugin: "nav2_controller::FeasiblePathHandler"
  prune_distance: 2.0
  enforce_path_inversion: True
  enforce_path_rotation: False
  inversion_xy_tolerance: 0.2
  inversion_yaw_tolerance: 0.4
  minimum_rotation_angle: 0.785
  reject_unit_path: False

```

更多细节请参阅 Controller Server 文档中的 Path Handler 部分。

该更新解决了 Navigate Through Poses 在接近中间 goal pose 时可能过早终止的问题。作为此修复的一部分，我们还引入以下 API 变更。

### GoalChecker

此前：

```
virtual bool isGoalReached(
  const geometry_msgs::msg::Pose & query_pose,
  const geometry_msgs::msg::Pose & goal_pose,
  const geometry_msgs::msg::Twist & velocity) = 0;

```

现在：

```
virtual bool isGoalReached(
  const geometry_msgs::msg::Pose & query_pose,
  const geometry_msgs::msg::Pose & goal_pose,
  const geometry_msgs::msg::Twist & velocity,
  const nav_msgs::msg::Path & transformed_global_plan) = 0;

```

新增参数：来自 path handler 的 transformed 且 pruned 的 global plan。

### Controller 插件

此前：

```
virtual void setPlan(const nav_msgs::msg::Path & path) = 0;

```

现在：

```
virtual void newPathReceived(const nav_msgs::msg::Path & raw_global_path) = 0;

```

该回调现应仅执行轻量任务（如重置内部状态）。controller 将在 `computeVelocityCommands()` 期间提供 processed plan。

此前：

```
virtual geometry_msgs::msg::TwistStamped computeVelocityCommands(
  const geometry_msgs::msg::PoseStamped & pose,
  const geometry_msgs::msg::Twist & velocity,
  nav2_core::GoalChecker * goal_checker) = 0;

```

现在：

```
virtual geometry_msgs::msg::TwistStamped computeVelocityCommands(
  const geometry_msgs::msg::PoseStamped & pose,
  const geometry_msgs::msg::Twist & velocity,
  nav2_core::GoalChecker * goal_checker,
  const nav_msgs::msg::Path & transformed_global_plan,
  const geometry_msgs::msg::PoseStamped & global_goal) = 0;

```

提供两个新参数：

- 来自 path handler 的 transformed 且 pruned 的 global plan。
- global plan 的最后一个 pose。

此外，作为在 controller server 中集中 path-handling 逻辑的一部分，各 controller 插件配置中也新增/移除了若干参数。

### DWB

移除的参数：

- `prune_plan`
- `shorten_transformed_plan`
- `prune_distance`
- `forward_prune_distance`
- `transform_tolerance`
- `publish_global_plan`
- `publish_transformed_plan`

新增的参数：

- `path_length_tolerance`

### RPP

移除的参数：

- `transform_tolerance`
- `max_robot_pose_search_dist`

### Graceful

移除的参数：

- `transform_tolerance`
- `max_robot_pose_search_dist`

### MPPI

移除的参数：

- `transform_tolerance`
- `prune_distance`
- `max_robot_pose_search_dist`
- `enforce_path_inversion`
- `inversion_xy_tolerance`
- `inversion_yaw_tolerance`

## 目标检查与导航的对称 yaw 容差

[PR #5833](https://github.com/ros-navigation/navigation2/pull/5833) 为目标检查与导航引入对称 yaw 容差特性，使对称机器人到达 goal 时无需不必要的 180° 旋转。

## Nav2 启用进程内通信选项

在 [PR 5804](https://github.com/ros-navigation/navigation2/pull/5804) 中，Nav2 新增启用进程内通信（Intra-process Communication）的选项。可在启动 Nav2 节点时将 `use_intra_process_comms` 参数设为 true。

目前默认禁用。请参考 [Performance in ROS 2: RMW, Node Composition, Intra-process Communication, and QoS](https://docs.nav2.org/tuning/index.html#performance-ros2) 与 [Nav2 栈中的 TB3/TB4 示例](https://github.com/ros-navigation/navigation2/tree/main/nav2_bringup/launch)。

## 新增 AxisGoalChecker 插件

新增 goal checker 插件 `AxisGoalChecker`，提供路径方向感知的目标检查。与基于距离的检查器不同，`AxisGoalChecker` 将机器人位置投影到路径最后一段定义的路径方向上，允许沿路径（`along_path_tolerance`）与垂直于路径（`cross_track_tolerance`）的独立容差。

关键参数：

- `along_path_tolerance`：沿路径方向的容差（默认：0.25m）
- `cross_track_tolerance`：垂直于路径的容差（默认：0.25m）
- `path_length_tolerance`：用于 goal checking 的最大剩余路径长度（默认：1.0m）
- `is_overshoot_valid`：为 true 时，允许机器人在仍位于容差内的情况下沿路径任意距离 overshoot 越过 goal（默认：false）

该 goal checker 特别适用于需要沿特定轴精确对齐的应用，如 docking 操作或仓库导航（横向精度与前后精度不同）。

完整配置见 [AxisGoalChecker](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/axis_goal_checker.html#configuring-nav2-controller-axis-goal-checker-plugin)。

## bt_navigator 新增 default_cancel_timeout 参数

在 [PR 5895](https://github.com/ros-navigation/navigation2/pull/5895) 中，新增 `default_cancel_timeout` 参数以解决 action 取消期间的超时问题，例如 `Failed to get result for follow_path in node halt!`。

默认值为 50 毫秒，应根据规划时间与整体系统性能调整。

## 支持 SMAC 规划器之间切换

在 [PR 5840](https://github.com/ros-navigation/navigation2/pull/5840) 之前，由于 SMAC planner 实现中的静态变量在创建多个实例时产生冲突，运行时在 SMAC planner 之间切换不受支持。该 PR 通过重构 SMAC planner 代码消除静态变量，使不同 SMAC planner 的多个实例可共存而无冲突。

## SmacPlannerLattice 支持 OMNI 解析扩展

[PR #5965](https://github.com/ros-navigation/navigation2/pull/5965) 为 `SmacPlannerLattice` 新增全向 (OMNI) 解析扩展支持。
当 lattice primitives 文件在其 metadata 中指定 `motion_model: "omni"` 时，规划器现自动：

- 对解析扩展与距离启发式使用 `SE2StateSpace`（直线加线性 heading 插值），而非 Dubins/Reeds-Shepp
- 在解析路径扩展中跳过 turning-radius 细化（SE2 路径与半径无关）
- 以 holonomic 模式配置 path smoother
- 发出警告并禁用 `allow_reverse_expansion`（对全向机器人无意义）

无需参数变更 — OMNI motion model 从 lattice 文件 metadata 自动检测。

Before:

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/smac_lattice_omni_before_1.png" alt="smac_lattice_omni_before_1.png" width="800">

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/smac_lattice_omni_before_2.png" alt="smac_lattice_omni_before_2.png" width="800">

After:

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/smac_lattice_omni_after_1.png" alt="smac_lattice_omni_after_1.png" width="800">

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/smac_lattice_omni_after_2.png" alt="smac_lattice_omni_after_2.png" width="800">

## bt_navigator 新增 bt_log_idle_transitions 参数

在 [PR 5963](https://github.com/ros-navigation/navigation2/pull/5963) 中，BT navigator 新增 `bt_log_idle_transitions` 参数。设为 `true`（默认）时，行为树中的 idle（无状态变化）转换会发布到 `/behavior_tree_log` topic 并输出到控制台。设为 `false` 时，仅记录状态变化，减少 topic 与控制台噪声。这在调试行为树执行时很有用，可避免被重复的 idle tick 消息淹没。

## 新增 IsWithinPathTrackingBounds 节点

在 [PR 5983](https://github.com/ros-navigation/navigation2/pull/5983) 中，新增行为树节点 `IsWithinPathTrackingBounds`，用于检查机器人是否在路径跟踪的指定边界内。示例见 [demo](https://github.com/ros-navigation/navigation2/blob/main/nav2_bt_navigator/behavior_trees/navigate_to_pose_w_bounds_check.xml)。

## RPP：min_distance_to_obstacle 修复与新增 allow_obstacle_checking_beyond_goal 参数

[PR #5677](https://github.com/ros-navigation/navigation2/pull/5677) 修复了启用 `use_velocity_scaled_lookahead_dist` 时 `min_distance_to_obstacle` 未正确执行的问题。此前，碰撞检查限于 carrot 距离；低速时该距离可能短于 `min_distance_to_obstacle`。例如 `min_lookahead_dist: 0.3`、`min_distance_to_obstacle: 0.9`、`max_lookahead_dist: 1.5` 时，若机器人尚未加速到 lookahead 达到 0.9m，障碍检查仅覆盖到 carrot 位置而非配置的 0.9m。碰撞检查器现正确将仿真距离延伸至 `min_distance_to_obstacle`（上限为 `max_lookahead_dist`），与当前 carrot 距离无关。

此外，参数处理器新增警告，提醒用户 `min_distance_to_obstacle` 无法完全执行的配置：

- 使用 `use_velocity_scaled_lookahead_dist` 时，若 `min_distance_to_obstacle` 超过 `max_lookahead_dist` 则发出警告。
- 使用恒定 `lookahead_dist` 时，若 `min_distance_to_obstacle` 超过 `lookahead_dist` 则发出警告。

还新增参数 `allow_obstacle_checking_beyond_goal`（默认：false）。默认情况下，沿投影轨迹的障碍检查在 goal 位置（路径终点）停止。启用后，碰撞检查可延续超过 goal 至 `min_distance_to_obstacle`，与剩余路径长度无关。该参数要求启用 `use_velocity_scaled_lookahead_dist` 且 `min_distance_to_obstacle` > 0.0。

## 基于 OpenMP 重构 Inflation 层

[PR #5933](https://github.com/ros-navigation/navigation2/pull/5933) 重构 Inflation 层以利用 OpenMP 并行处理，显著改善大地图性能。

新实现用 Felzenszwalb-Huttenlocher 距离变换算法替代先前的基于队列的 cell 迭代。
编译时若无 OpenMP，该层回退为单线程运行。

## 将 isStopped、isPathValid 与 isPoseOccupied 从 condition 节点移至 action 节点

在 [PR 5991](https://github.com/ros-navigation/navigation2/pull/5991) 中，以下节点从 condition 节点移至 action 节点并重命名：

- IsStopped 现为 CheckStopStatus
- IsPathValid 现为 ValidatePath
- IsPoseOccupied 现为 CheckPoseOccupied

该变更是因为这些行为树节点可能返回 RUNNING 或需要更长时间完成，不适合预期以 100 Hz tick 的行为树。

## Collision Monitor 防抖参数

[PR #6006](https://github.com/ros-navigation/navigation2/pull/6006) 为 Collision Monitor 与 Collision Detector 的多边形触发行为新增时间防抖控制：

- `<polygon_name>.trigger_consecutive_points`
- `<polygon_name>.release_consecutive_points`

值为 `1/1` 时保持单周期触发/释放行为。
实践中，大于 `1` 的值可在保持响应性的同时减少传感器噪声闪烁。

参见：

- [Collision Monitor Node](https://docs.nav2.org/configuration/packages/collision_monitor/configuring-collision-monitor-node.html#configuring-collision-monitor-node)
- [Collision Detector Node](https://docs.nav2.org/configuration/packages/collision_monitor/configuring-collision-detector-node.html#configuring-collision-detector-node)

## MPPI 按 critic 轨迹代价可视化

[PR #6036](https://github.com/ros-navigation/navigation2/pull/6036) 增强 MPPI 轨迹可视化，支持按 critic 着色代价。
启用 `visualize` 时，候选轨迹现以绿-黄-红渐变渲染为 cost-colored lines，碰撞轨迹显示为 magenta。
新参数 `critic_index_to_visualize`（默认 `0`）选择显示哪个 critic 的代价：`0` 显示所有 critic 的总代价，`1..N` 按索引选择单个 critic。
已移除 `publish_critics_stats` 参数；启用 `visualize` 时 critic 统计（`~/critics_stats` topic）现自动发布。

## Constrained Smoother 代价函数公式修正

[PR #6000](https://github.com/ros-navigation/navigation2/pull/6000) 更改 `nav2_constrained_smoother` 中的代价函数公式。因此可能需要调整 constrained smoother 的权重。

此前，`nav2_constrained_smoother` 使用 \(cost = w_1^2 * cost_1^4 + w_2^2 * cost_2^4 + ...\) 的代价公式，因为未考虑 Ceres Solver 对残差的内部平方。这导致优化器经常无法收敛。

现已考虑 Ceres 的内部平方，代价公式修正为 \(cost = w_1 * cost_1^2 + w_2 * cost_2^2 + ...\)。这使 constrained smoother 在测试中约快 10 倍，并得到收敛解与更优路径质量。详细改进分析见：[Issue #5072](https://github.com/ros-navigation/navigation2/issues/5072#issuecomment-3992795987)

不幸的是，所有用户都需要重新调权重，但将获得更快、更可靠的结果！

## ValidatePath / IsPathValid 参数变更

[PR #6027](https://github.com/ros-navigation/navigation2/pull/6027) 在 `ValidatePath` BT 节点与 `IsPathValid` 服务定义中将 `check_full_path` 参数重命名为 `stop_at_first_collision`。布尔语义取反：`check_full_path=false`（旧默认）等价于 `stop_at_first_collision=true`（新默认）。

此外，BT 节点与服务均新增 `max_lookahead_distance` 参数（默认 `-1.0`）。设为正值时，仅验证机器人前方该距离内的路径部分，在无需全路径验证时提高效率。

## Nav2 Loopback Simulator 转换为 C++

[PR #6062](https://github.com/ros-navigation/navigation2/pull/6062) 将 `nav2_loopback_sim` 从 Python 转换为 C++，以提升性能并与 Nav2 栈其余部分保持一致。CPU 消耗约改善 2 倍。

主要变更：

- `clock_publisher` 不再是独立节点，现嵌入 `loopback_simulator` 节点。此前 launch 两个节点的 launch 文件应更新为仅 launch `loopback_simulator` 节点。
- 新参数 `speed_factor`（默认 `1.0`）控制仿真时钟速度（如 `2.0` 表示 2 倍）。该参数可动态重配置。
- 新增参数 `publish_scan`、`odom_publish_dur` 与 `scan_noise_std`。

完整参数文档见 [Loopback Simulator](https://docs.nav2.org/configuration/packages/configuring-loopback-sim.html#configuring-loopback-sim)。

## 全局规划器插件原生接受 viapoints

[PR #5995](https://github.com/ros-navigation/navigation2/pull/5995) 更新 `BaseGlobalPlanner` 的 `createPath` API，新增 `std::vector<geometry_msgs::msg::PoseStamped>` 参数以接收中间点列表并传递给 planner 插件实现。

继承 `BaseGlobalPlanner` 的所有自定义 planner 插件须相应更新 `createPath` 函数签名。该变更不改变 `ComputePathThroughPoses` 逐段首尾相连的行为，但升级了 `ComputePathToPose` action。

## MPPI 运动模型采用基于插件的配置

[PR #6076](https://github.com/ros-navigation/navigation2/pull/6076) 为 MPPI 新增基于插件的 motion model 配置支持。

motion model 现须通过指定 plugin 设置：

```
MPPIController:
  plugin: "nav2_mppi_controller::MPPIController"
  motion_model: "diff_drive"
  diff_drive:
    plugin: "mppi::DiffDriveMotionModel"

```

支持的 motion model 插件：

- `mppi::DiffDriveMotionModel`：替代 `motion_model: DiffDrive`
- `mppi::OmniMotionModel`：替代 `motion_model: Omni`
- `mppi::AckermannMotionModel`：替代 `motion_model: Ackermann`

虽然 `motion_model` 参数默认值为 “diff_drive”，仍须如上所示为其指定 plugin。

## 自适应容差目标检查器

[PR #6052](https://github.com/ros-navigation/navigation2/pull/6052) 新增 adaptive tolerance goal checker。

adaptive tolerance goal checker 使用两种底层 goal 容差：fine 与 coarse。fine 容差用于机器人在 goal 附近时立即触发 goal reached（功能上与 simple goal checker 相同）；coarse 容差用于机器人在 goal 较远但未取得有意义进展（或预期不会取得进展）时触发 goal reached。满足以下任一条件即视为到达 goal：

- 机器人在 fine goal 容差内
- 机器人在 coarse goal 容差内，且线速度与角速度低于指定阈值并持续若干周期
- 机器人在 coarse goal 容差内，且到 goal 的距离在若干周期内未改善
- 机器人在 coarse goal 容差内，且已越过 finish line（通过 goal pose 且垂直于 coarse 容差内首个机器人 pose 的直线）

完整细节见 [AdaptiveToleranceGoalChecker](https://docs.nav2.org/configuration/packages/nav2_controller-plugins/adaptive_tolerance_goal_checker.html#configuring-nav2-controller-adaptive-tolerance-goal-checker-plugin)。

## Regulated Pure Pursuit Controller 移除 stateful 参数

[PR #6071](https://github.com/ros-navigation/navigation2/pull/6071) 从 Regulated Pure Pursuit Controller 移除 `stateful` 参数。该参数此前启用 stateful goal handling，使控制器在达到 XY 容差后保持 goal 活跃并继续对齐 heading，而非回退到 XY 位置修正。

GoalChecker 新增 `isGoalXYReached` API，检查 XY 位置是否已到达但 yaw 未到达。若在 goal checker 配置中将 stateful 设为 true，会考虑该参数。这消除了对单独 controller 插件参数的需求，该行为现一致应用于 Graceful controller、Rotation Shim controller 与 Regulated Pure Pursuit controller。

## 清除单个 Costmap 插件

[PR #6140](https://github.com/ros-navigation/navigation2/pull/6140) 扩展以下 costmap 清除服务，允许可选地清除所选 costmap 插件子集：

- ClearEntireCostmap
- ClearCostmapAroundRobot
- ClearCostmapAroundPose
- ClearCostmapExceptRegion

这些服务请求中新增字段 `plugins`，接收要清除的 plugin 名称列表。
若该字段为空，与之前一样清除所有 plugin。若提供特定 plugin 名称，仅清除这些 plugin，其余保持不变。
这对选择性清除特定层很有用（例如完全清除 obstacle 层而保持 static 层不变）。

服务请求中指定的任何 plugin 名称须满足以下条件。若不满足任一条件，不执行清除操作且服务返回失败响应：

- plugin 名称须对应 costmap 中当前已加载的 plugin。
- 请求的 plugin 须为 `clearable`。例如 `ObstacleLayer` 类型 plugin 可清除，而 `StaticLayer` 类型不可。

## MPPI Controller：按轴延迟补偿与命令历史回放

[PR #6154](https://github.com/ros-navigation/navigation2/pull/6154) 新增按轴补偿执行器与传输延迟的特性。若无此特性，规划器假设命令立即生效。在具有液压转向或其他延迟源的平台，该不匹配会导致路径跟踪振荡。该特性与设置 `open_loop: true` 配合效果最佳。

三个新的 MPPIController 参数，默认 `0.0`（特性禁用）：

- `model_delay_vx` — linear-x 命令延迟
- `model_delay_vy` — linear-y 命令延迟（仅 holonomic 平台）
- `model_delay_wz` — angular-z 命令延迟

非零时，optimizer 从最近发布命令（仍在传输中）的环形缓冲区按轴填充前 `round(delay / model_dt)` 个 rollout 步，并将 planned control sequence 前移相同步数。第一个新命令落在 rollout 位置，即实际执行位置。

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/mppi_delay_compensation_serpentines.png" alt="mppi_delay_compensation_serpentines.png" width="800">

该图展示 steering 延迟 600 ms 的车辆路径。无延迟补偿（左）时，控制器在规划路径附近振荡。启用延迟补偿 `model_delay_wz=0.6`（右）时，跟踪明显改善。

## SpeedFilter 路径前瞻

[PR #6150](https://github.com/ros-navigation/navigation2/pull/6150) 为 SpeedFilter 插件新增可选 path-lookahead 模式，通过 `enable_path_lookahead` 参数启用（默认禁用）。启用后，filter 沿规划路径前瞻，并在速度相关窗口内应用找到的最严格限速，使机器人在进入限速区域前减速。当 `enable_path_lookahead` 保持禁用时，限速仍仅应用于机器人当前 pose 的默认行为不变。控制前瞻行为的新参数见 [Speed Filter Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/speed_filter.html#speed-filter) 配置页。

## TruncatePathLocal BT 节点：robot_frame 重命名为 robot_base_frame

[PR #6242](https://github.com/ros-navigation/navigation2/pull/6242) 将输入端口 `robot_frame` 重命名为 `robot_base_frame`，以与 Nav2 命名约定对齐。该节点现使用 `deconflictPortAndParamFrame()`，在省略端口时尊重 BT Navigator 配置中的 `robot_base_frame` 参数，与 `GetCurrentPose`、`GoalReached` 等其他 BT 节点行为一致。

使用旧端口名的 `TruncatePathLocal` 行为树需要更新：

```
<!-- Before -->
<TruncatePathLocal robot_frame="base_link" ... />

<!-- After -->
<TruncatePathLocal robot_base_frame="base_link" ... />

```

## 非对称 Inflation 场

[PR #6118](https://github.com/ros-navigation/navigation2/pull/6118) 新增 asymmetric inflation field。

asymmetric inflation field 允许用户创建随 global path 移动 Voronoi 边界的非对称性。这在机器人应偏好靠右或靠左行驶、为其他参与者留出足够空间通过而无需 evasive maneuver 的场景中很有用。

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/asymmetric_layer_active.png" alt="asymmetric_layer_active1.png" width="800">

## Inflation Layer 自定义内切半径

[PR #6223](https://github.com/ros-navigation/navigation2/pull/6223) 为 Inflation Layer 新增 `custom_inscribed_radius` 参数，允许用户覆盖默认的基于 footprint 的内切半径。
设为负值（默认 `-1.0`）时，使用由机器人 footprint 计算的标准内切半径。

由机器人 footprint 计算的默认内切半径，会使内切半径区域内所有 cell 具有相同的 `INSCRIBED_INFLATED_OBSTACLE` 代价值。
因此，如下方两个示例所示，`footprintCost` 函数会返回相同值，因为它取 footprint 上的最高代价。

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/default_inscribed_radius_large_overlap.png" alt="default_inscribed_radius_large_overlap.png" width="800">

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/default_inscribed_radius_low_overlap.png" alt="default_inscribed_radius_low_overlap.png" width="800">

然而，若希望有更细粒度的代价分布以更好反映实际碰撞风险，这可能并不理想。
现借助新的 `custom_inscribed_radius` 参数，用户可设置覆盖默认值的自定义内切半径。
例如设为 `0.0` 将完全跳过内切半径区域，在 `LETHAL` 区域之后直接给出衰减代价分布。

<img src="https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/assets/custom_inscribed_radius_zero.png" alt="custom_inscribed_radius_zero.png" width="800">

> **警告**：这可能带来安全隐患！
> 更改内切半径可能对机器人安全产生严重影响。
> 该参数仅适用于显式定制以使用此类数据的 controller。
> 不适用于 global path planner 或依赖 footprint 内切半径的配置。

完整参数文档见 [Inflation Layer 配置指南](https://docs.nav2.org/configuration/packages/costmap-plugins/inflation.html)。
