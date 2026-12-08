# 编写新的 Planner Plugin（Writing a New Planner Plugin）

> 原文：[Writing a New Planner Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_nav2planner_plugin.html)  
> 所属：[Plugin Tutorials](../index.md)

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/plugin_tutorials/writing_new_planner_plugin/assets/nav2_straightline_gif.gif" alt="nav2_straightline_gif.gif" width="800">

</p>

## 概述（Overview）

本教程展示如何创建你自己的 planner plugin。

## 前置要求（Requirements）

- ROS 2（binary 或源码编译）
- Nav2（含依赖）
- Gazebo
- Turtlebot3

## 教程步骤（Tutorial Steps）

### 1- 创建新的 Planner Plugin

我们将创建一个简单的 straight-line planner。本教程带注释的代码位于 [navigation_tutorials](https://github.com/ros-navigation/navigation2_tutorials) 仓库的 `nav2_straightline_planner` 包中。该包可作为编写 planner plugin 的参考。

示例 plugin 继承自基类 `nav2_core::GlobalPlanner`。基类提供 5 个纯虚方法来实现 planner plugin，planner server 将使用 plugin 计算 trajectory。以下是需要实现的 planner plugin 方法：

| 虚方法 | 方法说明 | 必须重写？ |
| --- | --- | --- |
| `configure()` | 在 planner server 进入 `on_configure` 状态时调用。理想情况下应声明 ROS 参数并初始化 planner 成员变量。接收 4 个输入参数：父 node 的 shared pointer、planner 名称、tf buffer pointer、costmap 的 shared pointer。 | 是 |
| `activate()` | 在 planner server 进入 `on_activate` 状态时调用。理想情况下应实现 planner 进入 active 状态前的必要操作。 | 是 |
| `deactivate()` | 在 planner server 进入 `on_deactivate` 状态时调用。理想情况下应实现 planner 进入 inactive 状态前的必要操作。 | 是 |
| `cleanup()` | 在 planner server 进入 `on_cleanup` 状态时调用。理想情况下应清理 planner 创建的资源。 | 是 |
| `createPlan()` | 在 planner server 需要为指定 start pose、goal pose 和 intermediate viapoint pose 计算 global plan 时调用。返回 `nav_msgs::msg::Path` 形式的 global plan。接收 4 个输入参数：start pose、goal pose、intermediate pose 向量，以及检查 action 是否已 cancel 的 function。 | 是 |

本教程将使用 `StraightLine::configure()` 和 `StraightLine::createPlan()` 创建 straight-line planner。

在 planner 中，`configure()` 必须从 ROS 参数设置成员变量并完成必要初始化：

```
node_ = parent;
tf_ = tf;
name_ = name;
costmap_ = costmap_ros->getCostmap();
global_frame_ = costmap_ros->getGlobalFrameID();

// Parameter initialization
nav2_util::declare_parameter_if_not_declared(node_, name_ + ".interpolation_resolution", rclcpp::ParameterValue(0.1));
node_->get_parameter(name_ + ".interpolation_resolution", interpolation_resolution_);
```

此处 `name_ + ".interpolation_resolution"` 获取专属于本 planner 的 ROS 参数 `interpolation_resolution`。Nav2 允许加载多个 plugin，为保持组织清晰，每个 plugin 映射到某个 ID/名称。若要获取特定 plugin 的参数，使用 `<mapped_name_of_plugin>.<name_of_parameter>`，如上所示。例如示例 planner 映射到名称 "GridBased"，获取专属于 "GridBased" 的 `interpolation_resolution` 参数时使用 `Gridbased.interpolation_resolution`。换言之，`GridBased` 作为 plugin 特定参数的 namespace。后续讨论 parameters file（或 params file）时会进一步说明。

在 `createPlan()` 方法中，需要从给定 start 到 goal pose 创建 path，若提供了 intermediate viapoint 则途经这些点。`StraightLine::createPlan()` 以 start pose、goal pose 和 intermediate viapoint 向量调用，求解 global path planning 问题。成功后，将 path 转换为 `nav_msgs::msg::Path` 并返回 planner server。以下注释展示该方法的实现。

```
nav_msgs::msg::Path global_path;

// copy the viapoints and append the goal since intermediate points would not include the goal
std::vector<geometry_msgs::msg::PoseStamped> goals = viapoints;
goals.push_back(goal);

// Checking if the goal and start state is in the global frame
if (start.header.frame_id != global_frame_) {
  RCLCPP_ERROR(
    node_->get_logger(), "Planner will only except start position from %s frame",
    global_frame_.c_str());
  return global_path;
}

if (goal.header.frame_id != global_frame_) {
  RCLCPP_INFO(
    node_->get_logger(), "Planner will only except goal position from %s frame",
    global_frame_.c_str());
  return global_path;
}

global_path.poses.clear();
global_path.header.stamp = node_->now();
global_path.header.frame_id = global_frame_;

geometry_msgs::msg::PoseStamped start_i = start;
for (auto goal_i : goals)
{
  // calculating the number of loops for current value of interpolation_resolution_
  int total_number_of_loop = std::hypot(
    goal_i.pose.position.x - start_i.pose.position.x,
    goal_i.pose.position.y - start_i.pose.position.y) /
    interpolation_resolution_;
  double x_increment = (goal_i.pose.position.x - start_i.pose.position.x) / total_number_of_loop;
  double y_increment = (goal_i.pose.position.y - start_i.pose.position.y) / total_number_of_loop;

  for (int i = 0; i < total_number_of_loop; ++i) {
    geometry_msgs::msg::PoseStamped pose;
    pose.pose.position.x = start_i.pose.position.x + x_increment * i;
    pose.pose.position.y = start_i.pose.position.y + y_increment * i;
    pose.pose.position.z = 0.0;
    pose.pose.orientation.x = 0.0;
    pose.pose.orientation.y = 0.0;
    pose.pose.orientation.z = 0.0;
    pose.pose.orientation.w = 1.0;
    pose.header.stamp = node_->now();
    pose.header.frame_id = global_frame_;
    global_path.poses.push_back(pose);
  }
  start_i = goal_i;
}
global_path.poses.push_back(goal);

return global_path;
```

其余方法未使用，但必须重写。按规则我们已全部重写但留空。

### 2- 导出 planner plugin

创建自定义 planner 后，需要导出 planner plugin 以便 planner server 可见。plugin 在运行时加载，若不可见则 planner server 无法加载。在 ROS 2 中，导出和加载 plugin 由 `pluginlib` 处理。

本教程中，类 `nav2_straightline_planner::StraightLine` 作为基类 `nav2_core::GlobalPlanner` 动态加载。

- 导出 planner 需要两行代码：

```
#include "pluginlib/class_list_macros.hpp"
PLUGINLIB_EXPORT_CLASS(nav2_straightline_planner::StraightLine, nav2_core::GlobalPlanner)
```

注意导出 plugin 类需要 pluginlib。pluginlib 提供 `PLUGINLIB_EXPORT_CLASS` 宏来完成导出工作。

通常将这些行放在文件末尾，但技术上也可以放在文件顶部。

- 下一步是在包根目录创建 plugin 描述文件。例如教程包中的 `global_planner_plugin.xml`，包含以下信息：

  - `library path`：plugin 库名称及其位置
  - `class name`：类名（可选）。未设置时默认为 `class type`
  - `class type`：类类型
  - `base class`：基类名称
  - `description`：plugin 描述

```
<library path="nav2_straightline_planner_plugin">
  <class type="nav2_straightline_planner::StraightLine" base_class_type="nav2_core::GlobalPlanner">
    <description>This is an example plugin which produces straight path.</description>
  </class>
</library>
```

- 下一步是在 `CMakeLists.txt` 中使用 cmake 函数 `pluginlib_export_plugin_description_file()` 导出 plugin。该函数将 plugin 描述文件安装到 `share` 目录，并设置 ament index 使其可被发现。

```
pluginlib_export_plugin_description_file(nav2_core global_planner_plugin.xml)
```

- plugin 描述文件还需添加到 `package.xml`：

```
<export>
  <build_type>ament_cmake</build_type>
  <nav2_core plugin="${prefix}/global_planner_plugin.xml" />
</export>
```

- 编译后应已注册。可通过以下命令验证是否成功注册：

```
$ ros2 plugin list
```

应看到类似如下输出：

```
nav2_straightline_planner:
      Plugin(name='nav2_straightline_planner::StraightLine', type='nav2_straightline_planner::StraightLine', base='nav2_core::GlobalPlanner')
```

接下来使用该 plugin。

### 3- 通过 params 文件传入 plugin 名称

要启用 plugin，需按如下方式修改 `nav2_params.yaml`，将以下参数：

> **注意**  
> 对于 Galactic 及更高版本，`plugin_names` 和 `plugin_types` 已替换为单个 `plugins` string vector 用于 plugin 名称。类型现定义在 `plugin_name` namespace 的 `plugin:` 字段中（例如 `plugin: MyPlugin::Plugin`）。代码块中的行内注释将帮助你理解这一变化。

```
planner_server:
  ros__parameters:
    plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_navfn_planner::NavfnPlanner" # For Foxy and later. In Iron and older versions, "/" was used instead of "::"
      tolerance: 2.0
      use_astar: false
      allow_unknown: true
```

替换为：

```
planner_server:
  ros__parameters:
    plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_straightline_planner::StraightLine"
      interpolation_resolution: 0.1
```

在上述片段中，可见 `nav2_straightline_planner::StraightLine` planner 映射到 id `GridBased`。plugin 特定参数使用 `<plugin_id>.<plugin_specific_parameter>` 传入。

### 4- 运行 StraightLine plugin

运行已启用 navigation2 的 Turtlebot3 仿真。详细说明见 [Getting Started](../../getting-started/index.md)。快捷命令如下：

```
$ ros2 launch nav2_bringup tb3_simulation_launch.py params_file:=/path/to/your_params_file.yaml
```

然后在 RViz 中点击顶部的 "2D Pose Estimate" 按钮，在地图上指定位置，如 [Getting Started](../../getting-started/index.md) 所述。机器人将在地图上定位，然后点击 "Navigation2 goal" 并指定 planner 应考虑的 goal pose。之后 planner 将规划 path，机器人开始向 goal 移动。

---

返回 [Plugin Tutorials](../index.md)
