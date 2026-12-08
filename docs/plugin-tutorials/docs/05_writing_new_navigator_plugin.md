# 编写新的 Navigator Plugin（Writing a New Navigator Plugin）

> 原文：[Writing a New Navigator Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_navigator_plugin.html)  
> 所属：[Plugin Tutorials](../index.md)

## 概述（Overview）

本教程展示如何基于 `nav2_core::BehaviorTreeNavigator` 基类创建你自己的 behavior-tree navigator [plugin](https://index.ros.org/p/pluginlib/)。

本教程将回顾 `Navigate to Pose` behavior-tree navigator plugin，它是 Nav2 的基础 navigator，与 ROS 1 Navigation 互补，完成点到点导航。本教程将按 ROS 2 Iron 的代码和结构进行回顾。虽然随时间可能有小幅变化，但足以开始编写自己的 navigator；我们不预期该系统会有重大 API 变化。

若你有自定义 action message 定义，希望在 Navigation 中使用而非提供的 `NavigateToPose` 或 `NavigateThroughPoses` 接口（例如完整 coverage 或包含额外约束信息），编写自己的 Navigator 可能有益。Navigator 的作用是从请求中提取信息传递给 behavior tree / blackboard，填充 feedback 和 response，并在相关时维护 behavior tree 状态。behavior tree XML 将定义实际使用的导航逻辑。

## 前置要求（Requirements）

- ROS 2（binary 或源码编译）
- Nav2（含依赖）
- Gazebo
- Turtlebot3

## 教程步骤（Tutorial Steps）

### 1- 创建新的 Navigator Plugin

我们将实现纯点到点导航 behavior。本教程代码位于 [Nav2 的 BT Navigator 包](https://github.com/ros-navigation/navigation2/tree/main/nav2_bt_navigator)的 `NavigateToPoseNavigator` 中。该包可作为编写 plugin 的参考。

示例 plugin 类 `nav2_bt_navigator::NavigateToPoseNavigator` 继承自基类 `nav2_core::BehaviorTreeNavigator`。基类提供一组虚方法来实现 navigator plugin，BT Navigator server 在运行时或响应 ROS 2 action 处理导航请求时调用这些方法。

注意该类本身还有基类 `NavigatorBase`。该类提供非模板基类，用于将 plugin 加载到 vector 中以存储和调用 lifecycle node 的基本状态转换。其成员（如 `on_XYZ`）在 `BehaviorTreeNavigator` 中已实现并标记为 `final`，因此用户无法重写。你将实现的 API 是 `BehaviorTreeNavigator` 内的虚方法，而非 `NavigatorBase`。这些 `on_XYZ` API 在 `BehaviorTreeNavigator` 的必要函数中实现，以处理 behavior tree 和 action server 的样板逻辑，减少 navigator 实现间的代码重复（例如 `on_configure` 将创建 action server、注册 callback、用必要的基本信息填充 blackboard，然后调用用户定义的 `configure` 函数以满足额外用户需求）。

方法列表、说明及是否必须重写如下：

| 虚方法 | 方法说明 | 必须重写？ |
| --- | --- | --- |
| `getDefaultBTFilepath()` | 在初始化时调用，获取用于导航的默认 BT 文件路径。可通过参数、硬编码逻辑、sentinel 文件等实现。 | 是 |
| `configure()` | 在 BT navigator server 进入 `on_configure` 状态时调用。应实现 navigator 进入 active 状态前的必要操作，如获取参数、设置 blackboard 等。 | 否 |
| `activate()` | 在 BT navigator server 进入 `on_activate` 状态时调用。应实现 navigator 进入 active 状态前的必要操作，如创建 client 和 subscription。 | 否 |
| `deactivate()` | 在 BT navigator server 进入 `on_deactivate` 状态时调用。应实现 navigator 进入 inactive 状态前的必要操作。 | 否 |
| `cleanup()` | 在 BT navigator server 进入 `on_cleanup` 状态时调用。应清理 navigator 创建的资源。 | 否 |
| `goalReceived()` | 在 action server 收到新 goal 处理时调用。可通过返回签名接受或拒绝该 goal。若接受，可能需要从请求加载适当参数（如使用哪个 BT）、将请求参数添加到 blackboard 供应用使用，或重置内部状态。 | 是 |
| `onLoop()` | 在 behavior tree 循环期间周期性调用，用于检查状态，或更常见地向 client 发布 action feedback 状态。 | 是 |
| `onPreempt()` | 在新 goal 请求 preempt 当前正在处理的 goal 时调用。若新 goal 可行，应适当更新 BT 和 blackboard，使新请求可立即开始处理，而无需硬取消初始任务（即 preemption）。 | 是 |
| `goalCompleted()` | 在 goal 完成时调用，用于填充 action result 对象或在任务结束时进行额外检查。 | 是 |
| `getName()` | 调用以获取此 navigator 类型的名称。 | 是 |

在 Navigate to Pose Navigator 中，`configure()` 必须确定 blackboard 参数名称，goal 和 path 存储在这些名称下，这些是处理 `onLoop` 中 feedback 以及不同 behavior tree 节点之间通信的关键值。此外，此 navigator 类型独特地创建了指向自身的 client 和对 `goal_pose` topic 的 subscription，以便处理 Rviz2 默认配置中使用 Goal Pose 工具的请求。

```
bool NavigateToPoseNavigator::configure(
  rclcpp_lifecycle::LifecycleNode::WeakPtr parent_node,
  std::shared_ptr<nav2_util::OdomSmoother> odom_smoother)
{
  start_time_ = rclcpp::Time(0);
  auto node = parent_node.lock();

  if (!node->has_parameter("goal_blackboard_id")) {
    node->declare_parameter("goal_blackboard_id", std::string("goal"));
  }

  goal_blackboard_id_ = node->get_parameter("goal_blackboard_id").as_string();

  if (!node->has_parameter("path_blackboard_id")) {
    node->declare_parameter("path_blackboard_id", std::string("path"));
  }

  path_blackboard_id_ = node->get_parameter("path_blackboard_id").as_string();

  // Odometry smoother object for getting current speed
  odom_smoother_ = odom_smoother;

  self_client_ = rclcpp_action::create_client<ActionT>(node, getName());

  goal_sub_ = node->create_subscription<geometry_msgs::msg::PoseStamped>(
    "goal_pose",
    rclcpp::SystemDefaultsQoS(),
    std::bind(&NavigateToPoseNavigator::onGoalPoseReceived, this, std::placeholders::_1));
  return true;
}
```

blackboard ID 的值与 BT Navigator 提供的 odometry smoother 一起存储，用于后续填充有意义的 feedback。相应地，`cleanup` 方法将重置这些资源。此特定 navigator 未使用 activate 和 deactivate 方法。

```
bool NavigateToPoseNavigator::cleanup()
{
  goal_sub_.reset();
  self_client_.reset();
  return true;
}
```

在 `getDefaultBTFilepath()` 中，使用参数 `default_nav_to_pose_bt_xml` 获取导航请求未提供时使用的默认 behavior tree XML 文件，并用 behavior tree 热加载初始化 BT Navigator。若参数文件中未提供，则从 `nav2_bt_navigator` 包获取已知且合理的默认 XML 文件：

```
std::string NavigateToPoseNavigator::getDefaultBTFilepath(
  rclcpp_lifecycle::LifecycleNode::WeakPtr parent_node)
{
  std::string default_bt_xml_filename;
  auto node = parent_node.lock();

  if (!node->has_parameter("default_nav_to_pose_bt_xml")) {
    std::string pkg_share_dir =
      ament_index_cpp::get_package_share_directory("nav2_bt_navigator");
    node->declare_parameter<std::string>(
      "default_nav_to_pose_bt_xml",
      pkg_share_dir +
      "/behavior_trees/navigate_to_pose_w_replanning_and_recovery.xml");
  }

  node->get_parameter("default_nav_to_pose_bt_xml", default_bt_xml_filename);

  return default_bt_xml_filename;
}
```

收到 goal 时，需要判断该 goal 是否有效并应被处理。`goalReceived` 方法提供 `goal` 和返回值，表示是否正在处理。该信息发回 action server 以通知 client。本例中，需确保 goal 的 behavior tree 有效，否则无法继续。若有效，则可在 blackboard 上初始化 goal pose 并重置部分状态，以干净地处理新请求。

```
bool NavigateToPoseNavigator::goalReceived(ActionT::Goal::ConstSharedPtr goal)
{
  auto bt_xml_filename = goal->behavior_tree;

  if (!bt_action_server_->loadBehaviorTree(bt_xml_filename)) {
    RCLCPP_ERROR(
      logger_, "BT file not found: %s. Navigation canceled.",
      bt_xml_filename.c_str());
    return false;
  }

  initializeGoalPose(goal);

  return true;
}
```

goal 完成后，需要填充 Action 的 result（如有且有意义）。此 navigator 在导航请求成功完成时不包含 result 信息，因此该方法为空。其他 navigator 类型可填充提供的 `result` 对象。

```
void NavigateToPoseNavigator::goalCompleted(
  typename ActionT::Result::SharedPtr /*result*/,
  const nav2_behavior_tree::BtStatus /*final_bt_status*/)
{
}
```

若 goal 被 preempt（例如在处理现有请求时收到新的 action 请求），则调用 `onPreempt()` 判断新请求是否真实且适合 preempt 当前正在处理的 goal。例如，若该请求与现有 behavior tree 任务性质根本不同，或现有任务优先级更高，接受 preempt 请求可能不明智。

```
void NavigateToPoseNavigator::onPreempt(ActionT::Goal::ConstSharedPtr goal)
{
  RCLCPP_INFO(logger_, "Received goal preemption request");

  if (goal->behavior_tree == bt_action_server_->getCurrentBTFilename() ||
    (goal->behavior_tree.empty() &&
    bt_action_server_->getCurrentBTFilename() == bt_action_server_->getDefaultBTFilename()))
  {
    // if pending goal requests the same BT as the current goal, accept the pending goal
    // if pending goal has an empty behavior_tree field, it requests the default BT file
    // accept the pending goal if the current goal is running the default BT file
    initializeGoalPose(bt_action_server_->acceptPendingGoal());
  } else {
    RCLCPP_WARN(
      logger_,
      "Preemption request was rejected since the requested BT XML file is not the same "
      "as the one that the current goal is executing. Preemption with a new BT is invalid "
      "since it would require cancellation of the previous goal instead of true preemption."
      "\nCancel the current goal and send a new action request if you want to use a "
      "different BT XML file. For now, continuing to track the last goal until completion.");
    bt_action_server_->terminatePendingGoal();
  }
}
```

此处还可看到 `initializeGoalPose` 方法的调用。该方法将此 navigator 的 goal 参数设置到 blackboard 并重置重要状态信息，以便干净地复用 behavior tree 而不残留旧状态，如下所示：

```
void
NavigateToPoseNavigator::initializeGoalPose(ActionT::Goal::ConstSharedPtr goal)
{
  RCLCPP_INFO(
    logger_, "Begin navigating from current location to (%.2f, %.2f)",
    goal->pose.pose.position.x, goal->pose.pose.position.y);

  // Reset state for new action feedback
  start_time_ = clock_->now();
  auto blackboard = bt_action_server_->getBlackboard();
  blackboard->set<int>("number_recoveries", 0);  // NOLINT

  // Update the goal pose on the blackboard
  blackboard->set<geometry_msgs::msg::PoseStamped>(goal_blackboard_id_, goal->pose);
}
```

recovery counter 和 start time 都是 client 了解当前任务状态的重要 feedback 项（例如是否失败、遇到问题或耗时异常）。在 blackboard 上设置 goal 由 `ComputePathToPose` BT Action 节点用于规划到 goal 的新 route（其 path 通过先前设置的 blackboard ID 传递给 `FollowPath` BT 节点）。

最后实现的函数是 `onLoop`，为教程目的已简化。虽然 BT 遍历 tree 时调用此方法可做任何事情，但通常用此机会填充关于导航请求、robot 或 client 可能感兴趣的 metadata 的必要 feedback。

```
void NavigateToPoseNavigator::onLoop()
{
  auto feedback_msg = std::make_shared<ActionT::Feedback>();

  geometry_msgs::msg::PoseStamped current_pose = ...;
  auto blackboard = bt_action_server_->getBlackboard();
  nav_msgs::msg::Path current_path;
  blackboard->get<nav_msgs::msg::Path>(path_blackboard_id_, current_path);

  ...

  feedback_msg->distance_remaining = distance_remaining;
  feedback_msg->estimated_time_remaining = estimated_time_remaining;

  int recovery_count = 0;
  blackboard->get<int>("number_recoveries", recovery_count);
  feedback_msg->number_of_recoveries = recovery_count;
  feedback_msg->current_pose = current_pose;
  feedback_msg->navigation_time = clock_->now() - start_time_;

  bt_action_server_->publishFeedback(feedback_msg);
}
```

### 2- 导出 navigator plugin

创建自定义 navigator 后，需要导出 plugin 以便 BT Navigator server 可见。plugin 在运行时加载，若不可见则 server 无法加载。在 ROS 2 中，导出和加载 plugin 由 `pluginlib` 处理。

本教程中，类 `nav2_bt_navigator::NavigateToPoseNavigator` 作为基类 `nav2_core::NavigatorBase` 动态加载，原因如前所述。

- 导出 controller 需要两行代码：

```
#include "pluginlib/class_list_macros.hpp"
PLUGINLIB_EXPORT_CLASS(nav2_bt_navigator::NavigateToPoseNavigator, nav2_core::NavigatorBase)
```

注意导出 plugin 类需要 pluginlib。pluginlib 提供 `PLUGINLIB_EXPORT_CLASS` 宏来完成导出工作。

通常将这些行放在文件末尾，但技术上也可以放在文件顶部。

- 下一步是在包根目录创建 plugin 描述文件。例如教程包中的 `navigator_plugin.xml`，包含以下信息：

  - `library path`：plugin 库名称及其位置
  - `class name`：类名（可选）。未设置时默认为 `class type`
  - `class type`：类类型
  - `base class`：基类名称
  - `description`：plugin 描述

```
<library path="nav2_bt_navigator">
  <class type="nav2_bt_navigator::NavigateToPoseNavigator" base_class_type="nav2_core::NavigatorBase">
    <description>
      This is pure point-to-point navigation
    </description>
  </class>
</library>
```

- 下一步是在 `CMakeLists.txt` 中使用 CMake 函数 `pluginlib_export_plugin_description_file()` 导出 plugin。该函数将 plugin 描述文件安装到 `share` 目录，并设置 ament index 使其可被发现。

```
pluginlib_export_plugin_description_file(nav2_core navigator_plugin.xml)
```

- plugin 描述文件还需添加到 `package.xml`：

```
<export>
  <build_type>ament_cmake</build_type>
  <nav2_core plugin="${prefix}/navigator_plugin.xml" />
</export>
```

- 编译后应已注册。可通过以下命令验证是否成功注册：

```
$ ros2 plugin list
```

应看到类似如下输出：

```
nav2_bt_navigator:
      Plugin(name='nav2_bt_navigator::NavigateToPoseNavigator', type='nav2_bt_navigator::NavigateToPoseNavigator', base='nav2_core::NavigatorBase')
```

接下来使用该 plugin。

### 3- 通过 params 文件传入 plugin 名称

要启用 plugin，需按如下方式修改 `nav2_params.yaml`：

```
bt_navigator:
  ros__parameters:
    global_frame: map
    robot_base_frame: base_link
    transform_tolerance: 0.1
    default_nav_to_pose_bt_xml: replace/with/path/to/bt.xml # or $(find-pkg-share my_package)/behavior_tree/my_nav_to_pose_bt.xml
    default_nav_through_poses_bt_xml: replace/with/path/to/bt.xml # or $(find-pkg-share my_package)/behavior_tree/my_nav_through_poses_bt.xml
    goal_blackboard_id: goal
    goals_blackboard_id: goals
    path_blackboard_id: path
    navigators: ['navigate_to_pose', 'navigate_through_poses']
    navigate_to_pose:
      plugin: "nav2_bt_navigator::NavigateToPoseNavigator" # In Iron and older versions, "/" was used instead of "::"
    navigate_through_poses:
      plugin: "nav2_bt_navigator::NavigateThroughPosesNavigator" # In Iron and older versions, "/" was used instead of "::"
```

在上述片段中，可见 `nav2_bt_navigator::NavigateToPoseNavigator` plugin 映射到 id `navigate_to_pose`。plugin 特定参数使用 `<plugin_id>.<plugin_specific_parameter>` 传入。

### 4- 运行 plugin

运行已启用 Nav2 的 Turtlebot3 仿真。详细说明见 [Getting Started](../../getting-started/index.md)。快捷命令如下：

```
$ ros2 launch nav2_bringup tb3_simulation_launch.py params_file:=/path/to/your_params_file.yaml
```

然后在 RViz 中点击顶部的 "2D Pose Estimate" 按钮，在地图上指定位置，如 [Getting Started](../../getting-started/index.md) 所述。机器人将在地图上定位，然后点击 "Nav2 goal" 并指定目标 pose。之后 navigator 将按提供的 behavior tree XML 文件行为定义接管导航。

---

返回 [Plugin Tutorials](../index.md)
