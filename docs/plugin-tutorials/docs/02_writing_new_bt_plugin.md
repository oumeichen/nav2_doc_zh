# 编写新的 Behavior Tree Plugin（Writing a New Behavior Tree Plugin）

> 原文：[Writing a New Behavior Tree Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_bt_plugin.html)  
> 所属：[Plugin Tutorials](../index.md)

## 概述（Overview）

本教程展示如何创建你自己的 behavior tree（BT）plugin。BT plugin 作为 BT Navigator 处理导航逻辑时使用的 behavior tree XML 中的节点。

## 前置要求（Requirements）

- ROS 2（binary 或源码编译）
- Nav2（含依赖）
- Gazebo
- Turtlebot3

## 教程步骤（Tutorial Steps）

### 1- 创建新的 BT Plugin

我们将创建一个简单的 BT plugin 节点，用于在另一个 server 上执行 action。本示例分析 `nav2_behavior_tree` 包中最简单的 behavior tree action 节点——`wait` 节点。除 action BT 节点示例外，还可创建自定义 decorator、condition 和 control 节点。每种节点类型在 behavior tree 中都有独特角色，用于执行 planning、控制 BT 流程、检查 condition 状态或修改其他 BT 节点的输出。

本教程代码位于 [nav2_behavior_tree](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree) 包的 `wait_action` 节点中。该 action 节点可作为编写其他 action node plugin 的参考。

示例 plugin 继承自基类 `nav2_behavior_tree::BtActionNode`。该基类是对 BehaviorTree.CPP `BT::ActionNodeBase` 的封装，简化了使用 ROS 2 action client 的 BT action 节点。`BTActionNode` 既是 BT action，又使用 ROS 2 action 网络接口调用远程 server 执行工作。

处理其他类型 BT 节点（如 decorator、control、condition）时，使用对应的 BT 节点 `BT::DecoratorNode`、`BT::ControlNode` 或 `BT::ConditionNode`。对于不使用 ROS 2 action 接口的 BT action 节点，直接使用 `BT::ActionNodeBase` 基类。

`BTActionNode` 类提供 5 个虚方法，外加构造函数中的信息。以下是需要实现的 BT action plugin 方法：

| 方法 | 方法说明 | 必须？ |
| --- | --- | --- |
| Constructor | 构造函数，指定与 plugin 对应的 XML tag 名称、plugin 调用的 action server 名称，以及所需的 BehaviorTree.CPP 特殊配置。 | 是 |
| `providedPorts()` | 定义 BT 节点可拥有的 input 和 output port。类似 BT XML 中通过硬编码值或其他节点 output port 值定义的参数。 | 是 |
| `on_tick()` | 在 behavior tree 执行 tick 此 BT 节点时调用。用于获取动态更新（如新的 blackboard 值、input port 或参数），也可重置 action 状态。 | 否 |
| `on_wait_for_result()` | 在 behavior tree 节点等待所调用的 ROS 2 action server 返回结果时调用。可用于检查更新以 preempt 当前任务、检查 timeout，或在等待 action 完成时进行其他计算。 | 否 |
| `on_success()` | 在 ROS 2 action server 返回成功结果时调用。返回 BT 节点向 tree 报告的值。 | 否 |
| `on_aborted()` | 在 ROS 2 action server 返回 aborted 结果时调用。返回 BT 节点向 tree 报告的值。 | 否 |
| `on_cancelled()` | 在 ROS 2 action server 返回 cancelled 结果时调用。返回 BT 节点向 tree 报告的值。 | 否 |

本教程仅使用 `on_tick()` 方法。

在构造函数中，需要获取适用于 behavior tree 节点的非变量参数。本示例从 behavior tree XML 的 input port 获取 sleep 时长。

```
WaitAction::WaitAction(
  const std::string & xml_tag_name,
  const std::string & action_name,
  const BT::NodeConfiguration & conf)
: BtActionNode<nav2_msgs::action::Wait>(xml_tag_name, action_name, conf)
{
  int duration;
  getInput("wait_duration", duration);
  if (duration <= 0) {
    RCLCPP_WARN(
      node_->get_logger(), "Wait duration is negative or zero "
      "(%i). Setting to positive.", duration);
    duration *= -1;
  }

  goal_.time.sec = duration;
}
```

此处传入 `xml_tag_name`，告知 BT node plugin XML 中对应此节点的字符串。后续注册 BT 节点为 plugin 时会用到。还传入 plugin 调用以执行 behavior 的 action server 名称字符串，以及一组对大多数 node plugin 可忽略的配置。

然后调用 `BTActionNode` 构造函数。该构造函数以 ROS 2 action 类型为模板，因此传入 `nav2_msgs::action::Wait` action message 类型并转发其他输入。`BTActionNode` 有 `tick()` 方法，在 tree 调用此节点时由 behavior tree 直接调用。发送 action client goal 前会调用 `on_tick()`。

在构造函数体中，通过 `getInput` 获取 input port 参数 `wait_duration`，可在 tree 中每个 `wait` 节点实例独立配置。将其设为 `duration` 并写入 `goal_`。`goal_` 类变量是 ROS 2 action client 将发送给 action server 的 goal。本示例中，设置 duration 以便 action server 了解请求细节。

`providedPorts()` 方法用于定义 input 或 output port。port 可视为 behavior tree 节点从 behavior tree 本身获取的参数。本示例只有一个 input port `wait_duration`，可在 BT XML 中为每个 `wait` recovery 实例设置。指定类型 `int`、默认值 `1`、名称 `wait_duration` 及描述 `Wait time`。

```
static BT::PortsList providedPorts()
{
  return providedBasicPorts(
    {
      BT::InputPort<int>("wait_duration", 1, "Wait time")
    });
}
```

`on_tick()` 在 behavior tree tick 特定节点时调用。对于 wait BT 节点，我们只需在 blackboard 上通知 counter：对应 recovery 的 action plugin 已被 tick。这有助于统计单次导航运行中执行的 recovery 次数。也可记录或更新 `goal_` 的 waiting duration（若为变量 input）。

```
void WaitAction::on_tick()
{
  increment_recovery_count();
}
```

其余方法未使用，也不是必须重写的。仅部分 BT node plugin 需要重写 `on_wait_for_result()` 以检查 preemption 或 timeout。若未重写，success、aborted 和 cancelled 方法默认分别返回 `SUCCESS`、`FAILURE`、`SUCCESS`。

### 2- 导出 planner plugin

创建自定义 BT 节点后，需要导出 plugin，以便 behavior tree 加载自定义 BT XML 时可见。plugin 在运行时加载，若不可见则 BT Navigator server 无法加载或使用。在 BehaviorTree.CPP 中，导出和加载 plugin 由 `BT_REGISTER_NODES` 宏处理。

```
BT_REGISTER_NODES(factory)
{
  BT::NodeBuilder builder =
    [](const std::string & name, const BT::NodeConfiguration & config)
    {
      return std::make_unique<nav2_behavior_tree::WaitAction>(name, "wait", config);
    };

  factory.registerBuilder<nav2_behavior_tree::WaitAction>("Wait", builder);
}
```

在该宏中，必须创建 `NodeBuilder`，以便自定义 action 节点拥有非默认构造函数签名（用于 action 和 xml 名称）。该 lambda 返回所创建 behavior tree 节点的 unique pointer。在构造函数中填入相关信息，传入函数参数中的 `name` 和 `config`，并指定此 BT 节点将调用的 ROS 2 action server 名称，本例为 `Wait` action。

最后将 builder 交给 factory 注册。传给 factory 的 `Wait` 是 behavior tree XML 文件中对应此 BT node plugin 的名称。示例如下，`Wait` BT XML 节点指定非变量 input port `wait_duration` 为 5 秒。

```
<Wait wait_duration="5"/>
```

### 3- 在配置中添加 plugin 库名称

为使 BT Navigator 节点发现刚注册的 plugin，需在配置 YAML 文件的 bt_navigator 节点下列出 plugin 库名称。配置应类似下方，注意 `plugin_lib_names` 下的 `nav2_wait_action_bt_node`。

```
bt_navigator:
  ros__parameters:
    global_frame: map
    robot_base_frame: base_link
    odom_topic: /odom
    default_nav_to_pose_bt_xml: replace/with/path/to/bt.xml # or $(find-pkg-share my_package)/behavior_tree/my_nav_to_pose_bt.xml
    default_nav_through_poses_bt_xml: replace/with/path/to/bt.xml # or $(find-pkg-share my_package)/behavior_tree/my_nav_through_poses_bt.xml
    plugin_lib_names:
    - nav2_back_up_action_bt_node # other plugin
    - nav2_wait_action_bt_node    # our new plugin
```

### 4- 运行自定义 plugin

现在可以在 behavior tree 中使用自定义 BT 节点。例如 `navigate_w_replanning_and_recovery.xml` 文件如下所示。

在 `NavigateToPose` 的特定导航请求中选择此 BT XML 文件，或在 BT Navigator 配置 yaml 中设为默认 behavior tree。

```
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <RecoveryNode number_of_retries="6" name="NavigateRecovery">
      <PipelineSequence name="NavigateWithReplanning">
        <RateController hz="1.0">
          <RecoveryNode number_of_retries="1" name="ComputePathToPose">
            <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
            <ClearEntireCostmap name="ClearGlobalCostmap-Context" service_name="global_costmap/clear_entirely_global_costmap"/>
          </RecoveryNode>
        </RateController>
        <RecoveryNode number_of_retries="1" name="FollowPath">
          <FollowPath path="{path}" controller_id="FollowPath"/>
          <ClearEntireCostmap name="ClearLocalCostmap-Context" service_name="local_costmap/clear_entirely_local_costmap"/>
        </RecoveryNode>
      </PipelineSequence>
      <ReactiveFallback name="RecoveryFallback">
        <GoalUpdated/>
        <SequenceWithMemory name="RecoveryActions">
          <ClearEntireCostmap name="ClearLocalCostmap-Subtree" service_name="local_costmap/clear_entirely_local_costmap"/>
          <ClearEntireCostmap name="ClearGlobalCostmap-Subtree" service_name="global_costmap/clear_entirely_global_costmap"/>
          <Spin spin_dist="1.57"/>
          <Wait wait_duration="5"/>
        </SequenceWithMemory>
      </ReactiveFallback>
    </RecoveryNode>
  </BehaviorTree>
</root>
```

## 为 Input/Output port 使用自定义类型（Using custom types for Input/Output ports）

除标准类型外，`nav2_msgs` 或 `geometry_msgs` 等自定义类型也可用于 input/output port。

例如，可在 `providedPorts` 函数中如下定义 port 的自定义类型：

```
static PortsList providedPorts()
{
  return providedBasicPorts(
    BT::OutputPort<geometry_msgs::msg::Point>("position", "Position of the robot")
  });
}
```

在 behavior tree XML 中使用自定义类型作为 input/output port 时，需要从 string 转换，因为 XML 中的 port 以 string 表示，必须在代码中转换为对应数据类型。

例如，自定义类型 `geometry_msgs::msg::Point` 可如下转换：

```
namespace BT
{
template<>
inline geometry_msgs::msg::Point convertFromString(const StringView key)
{
  // three real numbers separated by semicolons
  auto parts = BT::splitString(key, ';');
  if (parts.size() != 3) {
    throw std::runtime_error("invalid number of fields for point attribute)");
  } else {
    geometry_msgs::msg::Point position;
    position.x = BT::convertFromString<double>(parts[0]);
    position.y = BT::convertFromString<double>(parts[1]);
    position.z = BT::convertFromString<double>(parts[2]);
    return position;
  }
}
}  // namespace BT
```

有关自定义类型转换的更多信息，请参阅 [bt_utils.hpp](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/include/nav2_behavior_tree/bt_utils.hpp) 或 BT.CPP 文档：[Parsing a string](https://www.behaviortree.dev/docs/tutorial-basics/tutorial_03_generic_ports#parsing-a-string)。

## 在 Groot 2 (PRO) 中可视化 blackboard 内容（Visualize the content of the blackboard in Groot 2 (PRO)）

若使用 Groot 2 Pro 付费版，可查看 BT 节点的 blackboard 内容。为此需将自定义 input/output 类型转换为 JSON 格式。示例如下：

```
namespace geometry_msgs::msg
{
BT_JSON_CONVERTER(geometry_msgs::msg::Point, msg)
{
  add_field("x", &msg.x);
  add_field("y", &msg.y);
  add_field("z", &msg.z);
}
}  // namespace geometry_msgs::msg
```

宏 `BT_JSON_CONVERTER` 必须放在待转换自定义类型的 namespace 内。若自定义类型由其他自定义类型组成，需先转换子类型再转换父类型。

定义转换后，需在 `providedPorts` 函数中注册自定义类型。注册示例如下：

```
static PortsList providedPorts()
{
  // Register JSON definitions for the types used in the ports
  BT::RegisterJsonDefinition<geometry_msgs::msg::Point>();
  return providedBasicPorts(
    BT::OutputPort<geometry_msgs::msg::Point>("position", "Position of the robot")
  });
}
```

有关自定义类型转换的更多信息，请参阅 [json_utils.hpp](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/include/nav2_behavior_tree/json_utils.hpp) 或 BT.CPP 文档：[Visualize custom types in the Blackboard](https://www.behaviortree.dev/docs/tutorial-basics/tutorial_11_groot2/#visualize-custom-types-in-the-blackboard)。

> **注意**  
> Nav2 中使用的所有自定义类型已在 json_utils.hpp 中注册，可直接使用，无需再次注册。

---

返回 [Plugin Tutorials](../index.md)
