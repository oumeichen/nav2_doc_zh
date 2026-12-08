# 编写新的 Behavior Plugin（Writing a New Behavior Plugin）

> 原文：[Writing a New Behavior Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_behavior_plugin.html)  
> 所属：[Plugin Tutorials](../index.md)

## 概述（Overview）

本教程展示如何创建你自己的 Behavior Plugin。Behavior Plugin 运行在 behavior server 中。与 planner 和 controller server 不同，每个 behavior 都会托管各自独立的 action server。planner 和 controller 使用相同的 API，因为它们完成相同的任务；而 recovery 可用于执行多种任务，因此每个 behavior 都可以拥有独立的 action message 定义和 server。这为 behavior server 提供了极大的灵活性，使任何可想象的 behavior action 都能实现，且无需考虑与其他 behavior 的复用。

## 前置要求（Requirements）

- ROS 2（binary 或源码编译）
- Nav2（含依赖）
- Gazebo
- Turtlebot3

## 教程步骤（Tutorial Steps）

### 1- 创建新的 Behavior Plugin

我们将创建一个简单的 send SMS behavior。它使用 Twilio 通过 SMS 向远程运营中心发送消息。本教程代码位于 [navigation_tutorials](https://github.com/ros-navigation/navigation2_tutorials) 仓库的 `nav2_sms_behavior` 包中。该包可作为编写 Behavior Plugin 的参考。

示例 plugin 实现了 `nav2_core::Behavior` 的 plugin 类。不过，`nav2_behaviors` 中提供了便捷的 action 封装，因此本示例改用 `nav2_behaviors::TimedBehavior` 基类。该封装类派生自 `nav2_core` 类，因此仍可作为 plugin 使用，同时处理了 ROS 2 action server 所需的大部分样板代码。

`nav2_core` 基类提供 4 个纯虚方法来实现 Behavior Plugin。plugin 由 behavior server 加载并托管，但每个 plugin 提供各自独立的 action server 接口。若未使用 ``nav2_behaviors`` 封装，需要实现以下方法：

| 虚方法 | 方法说明 | 必须重写？ |
| --- | --- | --- |
| `configure()` | 在 server 进入 `on_configure` 状态时调用。理想情况下应声明 ROS 参数并初始化 behavior 成员变量。接收 4 个输入参数：父 node 的 shared pointer、behavior 名称、tf buffer pointer、collision checker 的 shared pointer。 | 是 |
| `activate()` | 在 behavior server 进入 `on_activate` 状态时调用。理想情况下应实现 behavior 进入 active 状态前的必要操作。 | 是 |
| `deactivate()` | 在 behavior server 进入 `on_deactivate` 状态时调用。理想情况下应实现 behavior 进入 inactive 状态前的必要操作。 | 是 |
| `cleanup()` | 在 behavior server 进入 `on_cleanup` 状态时调用。理想情况下应清理 behavior 创建的资源。 | 是 |

对于提供 ROS 2 action 接口及样板代码的 `nav2_behaviors` 封装，需要实现 4 个虚方法。本教程使用该封装，因此主要关注以下方法：

| 虚方法 | 方法说明 | 必须重写？ |
| --- | --- | --- |
| `onRun()` | 收到新的 behavior action 请求时立即调用。接收 action goal 并开始 behavior 初始化/处理。 | 是 |
| `onCycleUpdate()` | 按 behavior 更新频率调用，应完成必要的更新。例如 spin 时计算当前周期的 command velocity、发布并检查是否完成。 | 是 |
| `onConfigure()` | 在 behavior server 进入 `on_configure` 状态时调用。理想情况下应实现 behavior 进入 configured 状态前的操作（获取参数等）。 | 否 |
| `onCleanup()` | 在 behavior server 进入 `on_cleanup` 状态时调用。理想情况下应清理 behavior 创建的资源。 | 否 |
| `onActionCompletion()` | 在 action 完成时调用。理想情况下应填充 action result。 | 否 |

本教程将使用 `onRun()`、`onCycleUpdate()` 和 `onConfigure()` 创建 SMS behavior。为简洁起见，`onConfigure()` 将被跳过，但它仅用于声明参数。

在 recovery 中，`onRun()` 必须设置初始状态并启动 behavior。对于我们的 call for help behavior，可以在此方法中简单完成所有计算。

```
ResultStatus SendSms::onRun(const std::shared_ptr<const Action::Goal> command)
{
  std::string response;
  bool message_success = _twilio->send_message(
    _to_number,
    _from_number,
    command->message,
    response,
    "",
    false);

  if (!message_success) {
    RCLCPP_INFO(node_->get_logger(), "SMS send failed.");
    return ResultStatus{Status::FAILED};
  }

  RCLCPP_INFO(node_->get_logger(), "SMS sent successfully!");
  return ResultStatus{Status::SUCCEEDED};
}

```

我们接收 action goal `command` 并处理它。`command` 包含 `message` 字段，即要发送给 mothership 的消息。这是要通过 SMS 发送给运营中心的 "call for help" 消息。

我们使用 Twilio 服务完成此任务。请 [创建账户](https://www.twilio.com/) 并获取创建服务所需的全部信息（例如 `account_sid`、`auth_token` 和 phone number）。可在配置文件中将这些值设为参数，对应 `onConfigure()` 中的参数声明。

使用 `_twilio` 对象和配置文件中的账户信息发送消息，并在屏幕上记录消息是否发送成功。根据结果返回 `FAILED` 或 `SUCCEEDED`，供 action client 接收。

由于我们的 behavior 运行时间很短，`onCycleUpdate()` 非常简单。若 behavior 是长时间运行的（如 spin、导航到安全区域或脱困后等待帮助），则此函数会检查 timeout 或计算控制值。本示例中，我们已在 `onRun()` 中完成任务，因此直接返回 success。

```
ResultStatus SendSms::onCycleUpdate()
{
  return ResultStatus{Status::SUCCEEDED};
}

```

其余方法未使用，也不是必须重写的。

### 2- 导出 Behavior Plugin

创建自定义 behavior 后，需要导出 Behavior Plugin，以便 behavior server 可见。plugin 在运行时加载，若不可见则 behavior server 无法加载。在 ROS 2 中，导出和加载 plugin 由 `pluginlib` 处理。

本教程中，类 `nav2_sms_behavior::SendSms` 作为基类 `nav2_core::Behavior` 动态加载。

- 导出 behavior 需要两行代码：

```
#include "pluginlib/class_list_macros.hpp"
PLUGINLIB_EXPORT_CLASS(nav2_sms_behavior::SendSms, nav2_core::Behavior)

```

注意导出 plugin 类需要 pluginlib。pluginlib 提供 `PLUGINLIB_EXPORT_CLASS` 宏来完成导出工作。

通常将这些行放在文件末尾，但技术上也可以放在文件顶部。

- 下一步是在包根目录创建 plugin 描述文件。例如教程包中的 `behavior_plugin.xml`，包含以下信息：

  - `library path`：plugin 库名称及其位置
  - `class name`：类名（可选）。未设置时默认为 `class type`
  - `class type`：类类型
  - `base class`：基类名称
  - `description`：plugin 描述

```
<library path="nav2_sms_behavior_plugin">
  <class type="nav2_sms_behavior::SendSms" base_class_type="nav2_core::Behavior">
    <description>This is an example plugin which produces an SMS text message recovery.</description>
  </class>
</library>
```

- 下一步是在 `CMakeLists.txt` 中使用 cmake 函数 `pluginlib_export_plugin_description_file()` 导出 plugin。该函数将 plugin 描述文件安装到 `share` 目录，并设置 ament index 使其可被发现。

```
pluginlib_export_plugin_description_file(nav2_core behavior_plugin.xml)
```

- plugin 描述文件还需添加到 `package.xml`：

```
<export>
  <build_type>ament_cmake</build_type>
  <nav2_core plugin="${prefix}/behavior_plugin.xml" />
</export>
```

- 编译后应已注册。可通过以下命令验证是否成功注册：

```
$ ros2 plugin list
```

应看到类似如下输出：

```
nav2_sms_behavior:
      Plugin(name='nav2_sms_behavior::SendSms', type='nav2_sms_behavior::SendSms', base='nav2_core::Behavior')
```

接下来使用该 plugin。

### 3- 通过 params 文件传入 plugin 名称

要启用 plugin，需按如下方式修改 `nav2_params.yaml`，将以下参数：

```
behavior_server:  # Humble and later
recoveries_server:  # Galactic and earlier
  ros__parameters:
    costmap_topic: local_costmap/costmap_raw
    footprint_topic: local_costmap/published_footprint
    cycle_frequency: 10.0
    behavior_plugins: ["spin", "backup", "wait"]  # Humble and later
    recovery_plugins: ["spin", "backup", "wait"]  # Galactic and earlier
    spin:
      plugin: "nav2_behaviors::Spin" # In Iron and older versions, "/" was used instead of "::"
    backup:
      plugin: "nav2_behaviors::BackUp" # In Iron and older versions, "/" was used instead of "::"
    wait:
      plugin: "nav2_behaviors::Wait" # In Iron and older versions, "/" was used instead of "::"
    global_frame: odom
    robot_base_frame: base_link
    transform_tolerance: 0.1
    simulate_ahead_time: 2.0
    max_rotational_vel: 1.0
    min_rotational_vel: 0.4
    rotational_acc_lim: 3.2
```

替换为：

```
behavior_server:  # Humble and newer
recoveries_server:  # Galactic and earlier
  ros__parameters:
    local_costmap_topic: local_costmap/costmap_raw
    local_footprint_topic: local_costmap/published_footprint
    global_costmap_topic: global_costmap/costmap_raw
    global_footprint_topic: global_costmap/published_footprint
    cycle_frequency: 10.0
    behavior_plugins: ["spin", "backup", "wait","send_sms"]  # Humble and newer
    recovery_plugins: ["spin", "backup", "wait","send_sms"]  # Galactic and earlier
    spin:
      plugin: "nav2_behaviors::Spin" # In Iron and older versions, "/" was used instead of "::"
    backup:
      plugin: "nav2_behaviors::BackUp" # In Iron and older versions, "/" was used instead of "::"
    wait:
      plugin: "nav2_behaviors::Wait" # In Iron and older versions, "/" was used instead of "::"
    send_sms:
      plugin: "nav2_sms_behavior::SendSms" # In Iron and older versions, "/" was used instead of "::"
    account_sid: ... # your sid
    auth_token: ... # your token
    from_number: ... # your number
    to_number: ... # the operations center number
    global_frame: odom
    robot_base_frame: base_link
    transform_tolerance: 0.1
    simulate_ahead_time: 2.0
    max_rotational_vel: 1.0
    min_rotational_vel: 0.4
    rotational_acc_lim: 3.2
```

在上述片段中，我们在 `send_sms` ROS 2 action server 名称下添加了 SMS behavior，并告知 behavior server `send_sms` 的类型为 `SendSms`，同时提供 Twilio 账户参数。

### 4- 运行 Behavior Plugin

运行已启用 Nav2 的 Turtlebot3 仿真。详细说明见 [Getting Started](../../getting-started/index.md)。快捷命令如下：

```
$ ros2 launch nav2_bringup tb3_simulation_launch.py params_file:=/path/to/your_params_file.yaml
```

在新终端中运行：

```
$ ros2 action send_goal "send_sms" nav2_sms_behavior/action/SendSms "{message : Hello!! Navigation2 World }"
```

---

返回 [Plugin Tutorials](../index.md)
