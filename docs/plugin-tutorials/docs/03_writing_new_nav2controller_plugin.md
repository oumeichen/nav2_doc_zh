# 编写新的 Controller Plugin（Writing a New Controller Plugin）

> 原文：[Writing a New Controller Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_nav2controller_plugin.html)  
> 所属：[Plugin Tutorials](../index.md)

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/plugin_tutorials/writing_new_controller_plugin/assets/nav2_pure_pursuit_gif.gif" alt="nav2_pure_pursuit_gif.gif" width="800">

</p>

## 概述（Overview）

本教程展示如何创建你自己的 controller [plugin](https://index.ros.org/p/pluginlib/)。

本教程将实现基于 [论文](https://www.ri.cmu.edu/pub_files/pub3/coulter_r_craig_1992_1/coulter_r_craig_1992_1.pdf) 的 pure pursuit path tracking algorithm。建议先阅读该论文。

> **注意**  
> 本教程基于 Nav2 栈中 Regulated Pure Pursuit controller 的一个早期简化版本。与本教程对应的源码见 [此处](https://github.com/ros-navigation/navigation2_tutorials/tree/126902457c5c646b136569886d6325f070c1073d/nav2_pure_pursuit_controller)。

## 前置要求（Requirements）

- ROS 2（binary 或源码编译）
- Nav2（含依赖）
- Gazebo
- Turtlebot3

## 教程步骤（Tutorial Steps）

### 1- 创建新的 Controller Plugin

我们将实现 pure pursuit controller。本教程带注释的代码位于 [navigation_tutorials](https://github.com/ros-navigation/navigation2_tutorials) 仓库的 `nav2_pure_pursuit_controller` 包中。该包可作为编写 controller plugin 的参考。

示例 plugin 类 `nav2_pure_pursuit_controller::PurePursuitController` 继承自基类 `nav2_core::Controller`。基类提供一组虚方法来实现 controller plugin，controller server 在运行时调用这些方法计算 velocity command。方法列表、说明及是否必须重写如下：

| 虚方法 | 方法说明 | 必须重写？ |
| --- | --- | --- |
| `configure()` | 在 controller server 进入 `on_configure` 状态时调用。理想情况下应声明 ROS 参数并初始化 controller 成员变量。接收 4 个输入参数：父 node 的 weak pointer、controller 名称、tf buffer pointer、costmap 的 shared pointer。 | 是 |
| `activate()` | 在 controller server 进入 `on_activate` 状态时调用。理想情况下应实现 controller 进入 active 状态前的必要操作。 | 是 |
| `deactivate()` | 在 controller server 进入 `on_deactivate` 状态时调用。理想情况下应实现 controller 进入 inactive 状态前的必要操作。 | 是 |
| `cleanup()` | 在 controller server 进入 `on_cleanup` 状态时调用。理想情况下应清理 controller 创建的资源。 | 是 |
| `newPathReceived()` | 在 global plan 更新时调用。理想情况下应只做最少工作，例如提取可能感兴趣的全局信息（收到新 path 时重置内部状态）。 | 是 |
| `computeVelocityCommands()` | 在 controller server 需要新的 velocity command 以使机器人沿 global path 行驶时调用。返回 `geometry_msgs::msg::TwistStamped`，表示机器人驱动用的 velocity command。接收 5 个参数：当前 robot pose 引用、当前 velocity、指向 `nav2_core::GoalChecker` 的 pointer、path handler plugin 输出的 `transformed_global_plan`，以及 global plan 的最后一个 pose。 | 是 |
| `cancel()` | 在 controller server 收到 cancel 请求时调用。若未实现，controller 收到 cancel 请求后会立即停止。若已实现，controller 可更优雅地停止并在完成后通知 controller server。 | 否 |
| `setSpeedLimit()` | 在需要限制机器人最大 linear speed 时调用。speed limit 可用绝对值（m/s）或相对最大机器人速度的百分比表示。通常 maximum rotational speed 会随 maximum linear speed 的变化成比例限制，以保持当前机器人行为不变。 | 是 |

本教程将使用 `PurePursuitController::configure`、`PurePursuitController::newPathReceived` 和 `PurePursuitController::computeVelocityCommands` 方法。

在 controller 中，`configure()` 必须从 ROS 参数设置成员变量并执行必要的初始化。

```
void PurePursuitController::configure(
  const rclcpp_lifecycle::LifecycleNode::WeakPtr & parent,
  std::string name, std::shared_ptr<tf2_ros::Buffer> tf,
  std::shared_ptr<nav2_costmap_2d::Costmap2DROS> costmap_ros)
{
  node_ = parent;
  auto node = node_.lock();

  costmap_ros_ = costmap_ros;
  tf_ = tf;
  plugin_name_ = name;
  logger_ = node->get_logger();
  clock_ = node->get_clock();

  declare_parameter_if_not_declared(
    node, plugin_name_ + ".desired_linear_vel", rclcpp::ParameterValue(
      0.2));
  declare_parameter_if_not_declared(
    node, plugin_name_ + ".lookahead_dist",
    rclcpp::ParameterValue(0.4));
  declare_parameter_if_not_declared(
    node, plugin_name_ + ".max_angular_vel", rclcpp::ParameterValue(
      1.0));
  declare_parameter_if_not_declared(
    node, plugin_name_ + ".transform_tolerance", rclcpp::ParameterValue(
      0.1));

  node->get_parameter(plugin_name_ + ".desired_linear_vel", desired_linear_vel_);
  node->get_parameter(plugin_name_ + ".lookahead_dist", lookahead_dist_);
  node->get_parameter(plugin_name_ + ".max_angular_vel", max_angular_vel_);
  double transform_tolerance;
  node->get_parameter(plugin_name_ + ".transform_tolerance", transform_tolerance);
  transform_tolerance_ = rclcpp::Duration::from_seconds(transform_tolerance);
}
```

此处 `plugin_name_ + ".desired_linear_vel"` 获取专属于本 controller 的 ROS 参数 `desired_linear_vel`。Nav2 允许加载多个 plugin，为保持组织清晰，每个 plugin 映射到某个 ID/名称。若要获取特定 plugin 的参数，使用 `<mapped_name_of_plugin>.<name_of_parameter>`，如上所示。例如示例 controller 映射到名称 `FollowPath`，获取专属于 "FollowPath" 的 `desired_linear_vel` 参数时使用 `FollowPath.desired_linear_vel`。换言之，`FollowPath` 作为 plugin 特定参数的 namespace。后续讨论 parameters file（或 params file）时会进一步说明。

传入的参数存入成员变量，以便后续需要时使用。

desired velocity 的计算在 `computeVelocityCommands()` 中进行。该方法根据当前 velocity 和 pose 计算 desired velocity command。第三个参数是指向 `nav2_core::GoalChecker` 的 pointer，用于检查是否到达 goal；本示例不使用。第四个参数是已变换到 local costmap frame 并裁剪到 costmap 边界内相关部分的 global plan；本示例将其从 costmap global frame 变换到 robot base frame，pure pursuit 将跟踪该 path。第五个参数是 global plan 的最后一个 pose；本示例不使用。pure pursuit algorithm 计算 velocity command，使机器人尽可能紧密地跟随 global path。该 algorithm 假设 constant linear velocity，并根据 global path 曲率计算 angular velocity。

```
geometry_msgs::msg::TwistStamped PurePursuitController::computeVelocityCommands(
  const geometry_msgs::msg::PoseStamped & pose,
  const geometry_msgs::msg::Twist & velocity,
  nav2_core::GoalChecker * /*goal_checker*/,
  const nav_msgs::msg::Path & transformed_global_plan,
  const geometry_msgs::msg::PoseStamped & /*global_goal*/)
{
  // Transform the plan from costmap's global frame to robot base frame
  nav_msgs::msg::Path transformed_plan;
  if (!nav2_util::transformPathInTargetFrame(
      transformed_global_plan, transformed_plan, *tf_,
      costmap_ros_->getBaseFrameID(), costmap_ros_->getTransformTolerance()))
  {
    throw nav2_core::ControllerTFError(
    "Unable to transform plan pose into local frame");
  }

  // Find the first pose which is at a distance greater than the specified lookahead distance
  auto goal_pose = std::find_if(
    global_plan_.poses.begin(), global_plan_.poses.end(),
    [&](const auto & global_plan_pose) {
      return hypot(
        global_plan_pose.pose.position.x,
        global_plan_pose.pose.position.y) >= lookahead_dist_;
    })->pose;

  double linear_vel, angular_vel;

  // If the goal pose is in front of the robot then compute the velocity using the pure pursuit algorithm
  // else rotate with the max angular velocity until the goal pose is in front of the robot
  if (goal_pose.position.x > 0) {

    auto curvature = 2.0 * goal_pose.position.y /
      (goal_pose.position.x * goal_pose.position.x + goal_pose.position.y * goal_pose.position.y);
    linear_vel = desired_linear_vel_;
    angular_vel = desired_linear_vel_ * curvature;
  } else {
    linear_vel = 0.0;
    angular_vel = max_angular_vel_;
  }

  // Create and publish a TwistStamped message with the desired velocity
  geometry_msgs::msg::TwistStamped cmd_vel;
  cmd_vel.header.frame_id = pose.header.frame_id;
  cmd_vel.header.stamp = clock_->now();
  cmd_vel.twist.linear.x = linear_vel;
  cmd_vel.twist.angular.z = max(
    -1.0 * abs(max_angular_vel_), min(
      angular_vel, abs(
        max_angular_vel_)));

  return cmd_vel;
}
```

其余方法未使用，但必须重写。按规则我们已全部重写但留空。

### 2- 导出 controller plugin

创建自定义 controller 后，需要导出 controller plugin 以便 controller server 可见。plugin 在运行时加载，若不可见则 controller server 无法加载。在 ROS 2 中，导出和加载 plugin 由 `pluginlib` 处理。

本教程中，类 `nav2_pure_pursuit_controller::PurePursuitController` 作为基类 `nav2_core::Controller` 动态加载。

- 导出 controller 需要两行代码：

```
#include "pluginlib/class_list_macros.hpp"
PLUGINLIB_EXPORT_CLASS(nav2_pure_pursuit_controller::PurePursuitController, nav2_core::Controller)
```

注意导出 plugin 类需要 pluginlib。pluginlib 提供 `PLUGINLIB_EXPORT_CLASS` 宏来完成导出工作。

通常将这些行放在文件末尾，但技术上也可以放在文件顶部。

- 下一步是在包根目录创建 plugin 描述文件。例如教程包中的 `pure_pursuit_controller_plugin.xml`，包含以下信息：

  - `library path`：plugin 库名称及其位置
  - `class name`：类名（可选）。未设置时默认为 `class type`
  - `class type`：类类型
  - `base class`：基类名称
  - `description`：plugin 描述

```
<library path="nav2_pure_pursuit_controller">
  <class type="nav2_pure_pursuit_controller::PurePursuitController" base_class_type="nav2_core::Controller">
    <description>
      This is pure pursuit controller
    </description>
  </class>
</library>
```

- 下一步是在 `CMakeLists.txt` 中使用 CMake 函数 `pluginlib_export_plugin_description_file()` 导出 plugin。该函数将 plugin 描述文件安装到 `share` 目录，并设置 ament index 使其可被发现。

```
pluginlib_export_plugin_description_file(nav2_core pure_pursuit_controller_plugin.xml)
```

- plugin 描述文件还需添加到 `package.xml`：

```
<export>
  <build_type>ament_cmake</build_type>
  <nav2_core plugin="${prefix}/pure_pursuit_controller_plugin.xml" />
</export>
```

- 编译后应已注册。可通过以下命令验证是否成功注册：

```
$ ros2 plugin list
```

应看到类似如下输出：

```
nav2_pure_pursuit_controller:
      Plugin(name='nav2_pure_pursuit_controller::PurePursuitController', type='nav2_pure_pursuit_controller::PurePursuitController', base='nav2_core::Controller')
```

接下来使用该 plugin。

### 3- 通过 params 文件传入 plugin 名称

要启用 plugin，需按如下方式修改 `nav2_params.yaml`：

```
controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath"]

    FollowPath:
      plugin: "nav2_pure_pursuit_controller::PurePursuitController" # In Iron and older versions, "/" was used instead of "::"
      debug_trajectory_details: True
      desired_linear_vel: 0.2
      lookahead_dist: 0.4
      max_angular_vel: 1.0
      transform_tolerance: 1.0
```

在上述片段中，可见 `nav2_pure_pursuit_controller::PurePursuitController` controller 映射到 id `FollowPath`。plugin 特定参数使用 `<plugin_id>.<plugin_specific_parameter>` 传入。

### 4- 运行 Pure Pursuit Controller plugin

运行已启用 Nav2 的 Turtlebot3 仿真。详细说明见 [Getting Started](../../getting-started/index.md)。快捷命令如下：

```
$ ros2 launch nav2_bringup tb3_simulation_launch.py params_file:=/path/to/your_params_file.yaml
```

然后在 RViz 中点击顶部的 "2D Pose Estimate" 按钮，在地图上指定位置，如 [Getting Started](../../getting-started/index.md) 所述。机器人将在地图上定位，然后点击 "Nav2 goal" 并指定目标 pose。之后 controller 将使机器人沿 global path 行驶。

---

返回 [Plugin Tutorials](../index.md)
