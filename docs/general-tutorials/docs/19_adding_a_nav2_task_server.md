# 添加新的 Nav2 任务服务器

> 原文：[Adding a New Nav2 Task Server](https://docs.nav2.org/tutorials/docs/adding_a_nav2_task_server.html)  
> 所属：[General Tutorials](../index.md)

Nav2 任务服务器由服务端逻辑组成，用于完成各类请求，通常由自主系统或 Behavior Tree Navigator 调用。本指南讨论向 Nav2 添加新任务服务器（如 Controller、Behavior、Smoother、Planner 服务器）所需的核心组件，即如何为启动与状态管理配置新的 Lifecycle 组件节点，以及如何传递语义明确的错误码（如需要）。

本教程不涵盖如何添加与新建 Task Server 配套的 Behavior Tree 节点；该内容详见 [Writing a New Behavior Tree Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_bt_plugin.html#writing-new-nbt-plugin)，以便在 BT Navigator 的行为树中调用该 Task Server。

若你创建了可能对社区有通用价值的新 Task Server，可考虑联系维护者将其纳入 Nav2 项目！Nav2 因用户贡献而不断改善。

## Lifecycle 节点

Lifecycle 节点是 Nav2 任务服务器的第一个关键组件。Lifecycle 节点在 ROS 2 中引入，用于系统化管理机器人运行中各节点的启动与关闭。使用 Lifecycle 节点可确保所有节点在开始执行前成功实例化；若有节点无响应，Nav2 会关闭所有节点。

Lifecycle 节点包含状态机转换，使 ROS 2 服务器行为可预测。Nav2 中的 Lifecycle 节点转换由 `Lifecycle Manager` 处理。Lifecycle Manager 转换 Lifecycle 节点状态，并提供对系统状态的更强控制。

Lifecycle 节点的主要状态为 `Unconfigured`、`Inactive`、`Active` 与 `Finalized`。实例化后，Lifecycle 节点处于 `Unconfigured` 状态。Lifecycle Manager 通过 `Configuring` 转换将节点从 `Unconfigured` 变为 `Inactive`。`Configuring` 转换设置所有配置参数并完成必要准备，如内存分配以及静态发布/订阅话题的设置。`Inactive` 状态下节点可重新配置参数，但不能执行处理。从 `Inactive` 状态，Lifecycle Manager 通过 `Activating` 转换将节点变为 `Active`，这是主要工作状态。`Active` 状态下节点可执行任何处理操作。若节点崩溃，Lifecycle Manager 会关闭系统以防严重故障。关闭时执行必要清理，节点通过 `Deactivating`、`CleaningUp` 与 `ShuttingDown` 转换进入 `Finalized` 状态。

> **参见**  
> 有关 Lifecycle 管理的更多信息，请参阅 [Managed Nodes](https://design.ros2.org/articles/node_lifecycle.html)。

你可能希望将自有节点集成到 Nav2 框架，或为系统添加新的 lifecycle 节点。例如，添加一个名为 `sensor_driver` 的假想 lifecycle 节点，并通过 Nav2 Lifecycle Manager 控制，以确保在激活导航前传感器数据可用。可在启动文件中添加 `sensor_driver` 节点，并将其加入 `lifecycle_manager` 在导航前激活的节点列表，如下例：

```
lifecycle_nodes = ['sensor_driver',
                   'controller_server',
                   'smoother_server',
                   'planner_server',
                   'behavior_server',
                   'bt_navigator',
                   'waypoint_follower']

...

Node(
    package='nav2_sensor_driver',
    executable='sensor_driver',
    name='sensor_driver',
    output='screen',
    parameters=[configured_params],
    remappings=remappings),

Node(
    package='nav2_lifecycle_manager',
    executable='lifecycle_manager',
    name='lifecycle_manager_navigation',
    output='screen',
    parameters=[{'autostart': autostart},
                {'node_names': lifecycle_nodes}]),

```

上例中，由 Lifecycle Manager 处理的节点通过 `node_names` 参数设置。`node_names` 接受有序列表，Lifecycle Manager 按顺序逐个对节点执行启动转换（`Configuring` 与 `Activating`），关闭时按相反顺序处理。因此 `sensor_driver` 列在其他导航服务器之前，以便在激活导航服务器前传感器数据可用。

Lifecycle Manager 的另外两个参数是 `autostart` 与 `bond_timeout`。若希望在启动时将节点转换到 `Active` 状态，将 `autostart` 设为 `true`；否则需手动触发 Lifecycle Manager 启动系统。`bond_timeout` 设置等待时间，用于在节点无响应时决定是否关闭所有节点。

> **注意**  
> Lifecycle Manager 参数的更多信息见 [Lifecycle Manager 配置指南](https://docs.nav2.org/configuration/packages/configuring-lifecycle.html)。

## 组合（Composition）

组合（Composition）是 Nav2 任务服务器的第二个关键组件，用于将多个节点放入同一进程以降低内存与 CPU 占用。在 Nav2 中，组合可将所有 Nav2 节点置于单进程而非分别启动，对嵌入式部署优化资源很有用。

> **参见**  
> 有关 Composition 的更多信息见 [此处](https://docs.ros.org/en/rolling/Tutorials/Intermediate/Composition.html)。

下面举例说明如何向系统添加新的 Nav2 服务器（假定为 `route_server`）。

我们使用启动文件将不同服务器组合到单进程。进程由 `ComposableNodeContainer` 容器建立，通过 `ComposableNode` 填充组合节点。该容器可像其他 Nav2 节点一样启动使用。

- 在启动文件中添加新的 `ComposableNode()` 实例，指向所选组件容器。

```
container = ComposableNodeContainer(
    name='my_container',
    namespace='',
    package='rclcpp_components',
    executable='component_container',
    composable_node_descriptions=[
        ComposableNode(
            package='nav2_route_server',
            plugin='nav2_route_server::RouteServer',
            name='nav2_route_server'),
    ],
    output='screen',
)

```

> **参见**  
> 示例见 composition demo 的 [composition_demo.launch.py](https://github.com/ros2/demos/blob/master/composition/launch/composition_demo.launch.py)。

- 在 `package.xml` 中添加包含该服务器的包。

```
<exec_depend>nav2_route_server</exec_depend>

```

## 错误码

Nav2 任务服务器也可在 action 响应中返回 `error_code` 与 `error_msg`（非必需）。若系统存在语义明确且可处理的失败类型，这是向应用传达这些失败的系统化方式，并可自动汇总到导航系统响应中。

请注意，0–9999 的错误码保留给 Nav2 内部服务器，每个服务器偏移 100；外部服务器从 10000 到 65535。下表展示当前服务器及预期的错误码结构。

| 服务器名称 | 保留 | 范围 |
| --- | --- | --- |
| … | NONE=0, UNKNOWN=1 | 2–99 |
| [Controller Server](https://github.com/ros-navigation/navigation2/blob/main/nav2_controller/src/controller_server.cpp) | NONE=0, UNKNOWN=100 | 101–199 |
| [Planner Server](https://github.com/ros-navigation/navigation2/blob/main/nav2_planner/src/planner_server.cpp)（compute_path_to_pose） | NONE=0, UNKNOWN=200 | 201–299 |
| [Planner Server](https://github.com/ros-navigation/navigation2/blob/main/nav2_planner/src/planner_server.cpp)（compute_path_through_poses） | NONE=0, UNKNOWN=300 | 301–399 |
| … | … | … |
| [Smoother Server](https://github.com/ros-navigation/navigation2/blob/main/nav2_smoother/src/nav2_smoother.cpp) | NONE=0, UNKNOWN=500 | 501–599 |
| [Waypoint Follower Server](https://github.com/ros-navigation/navigation2/blob/main/nav2_waypoint_follower/src/waypoint_follower.cpp) | NONE=0, UNKNOWN=600 | 601–699 |
| [Behavior Server](https://github.com/ros-navigation/navigation2/blob/main/nav2_behaviors/src/behavior_server.cpp) | NONE=0 | 701–799 |
| Coverage Server | NONE=0, UNKNOWN=800 | 801–899 |
| … | … | … |
| 最后一个 Nav2 服务器 | NONE=0, UNKNOWN=8900 | 8901–8999 |
| … | … | … |
| [Navigator](https://github.com/ros-navigation/navigation2/blob/main/nav2_bt_navigator/)（nav_to_pose） | NONE=0, UNKNOWN=9000 | 9001–9099 |
| [Navigator](https://github.com/ros-navigation/navigation2/blob/main/nav2_bt_navigator/)（nav_thru_poses） | NONE=0, UNKNOWN=9100 | 9101–9199 |
| [Navigator](https://github.com/ros-navigation/navigation2/blob/main/nav2_bt_navigator/)（最后一个 Navigator） | NONE=0, UNKNOWN=9900 | 9901–9999 |
| … | … | … |
| 第一个外部服务器 | NONE=0, UNKNOWN=10000 | 10001–10099 |
| … | … | … |

错误码与消息附加在 action 消息的响应中。route server 示例如下。注意须在消息结果定义中将错误码字段设为 `error_code`，错误消息字段设为 `error_msg`。

```
# Error codes
# Note: The expected priority order of the errors should match the message order
uint16 NONE=0 # 0 is reserved for NONE
uint16 UNKNOWN=10000 # first error code in the sequence is reserved for UNKNOWN

# User Error codes below
int16 INVALID_START=10001
int16 NO_VALID_ROUTE=10002

#goal definition
route_msgs/PoseStamped goal
route_msgs/PoseStamped start
string route_id
---
#result definition
nav_msgs/Route route
builtin_interfaces/Duration route_time
uint16 error_code
string error_msg
---

```

如消息所述，错误码优先级顺序应与消息顺序一致；0 保留给 NONE，序列中第一个错误码保留给 UNKNOWN。route server 为外部服务器，错误码从 10000 到 10099。

为确保服务器错误码及关联错误消息在系统中正确传递，须在 `nav2_params.yaml` 中配置它们。

BT Navigator 参数 `error_code_name_prefixes` 定义前缀列表，用于在行为树黑板中搜索可能生成的错误码与错误消息键是否存在及其内容。若黑板包含多个错误码键，则返回序列中最小错误码值及关联错误消息到 navigator action 消息的结果中。错误码枚举在软件栈中越高数值越大，即优先报告较低层失败。

```
error_code_name_prefixes:
  - assisted_teleop
  - backup
  - compute_path
  - dock_robot
  - drive_on_heading
  - follow_path
  - nav_thru_poses
  - nav_to_pose
  - spin
  - route
  - undock_robot
  - wait

```

## 结论

本节讨论了 Lifecycle 节点、Composition 与错误码——ROS 2 中重要且较新的概念。我们还展示了如何为新建节点/服务器在 Nav2 中实现这三者。这些概念有助于高效运行系统，建议在 Nav2 中广泛使用。
