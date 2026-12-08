# 在 ROS 2 / Nav2 中获取 Backtrace

> 原文：[Get Backtrace in ROS 2 / Nav2](https://docs.nav2.org/tutorials/docs/get_backtrace.html)  
> 所属：[General Tutorials](../index.md)

## 概述

本文说明获取 ROS 2 与 Nav2 backtrace 的一种方法。实现方式很多，但对缺乏 GDB 经验的新 C++ 开发者而言，这是不错的起点。

以下步骤说明如何修改 Nav2 栈，在特定服务器出现问题时获取 trace。本教程适用于仿真与实体机器人。

涵盖如何使用 `ros2 run` 从特定节点、使用 `ros2 launch` 从表示单节点的 launch 文件，以及从更复杂的多节点编排中获取 backtrace。完成本教程后，你应能在 ROS 2 中服务器崩溃时获取 backtrace。

## 预备知识

GDB 是 Unix 系统上最流行的 C++ 调试器。可用于确定崩溃原因并跟踪线程，也可在代码中设置断点以检查特定位置的内存值。

使用 GDB 是所有 C/C++ 软件开发者的关键技能。许多 IDE 内置调试器或 profiler，但 ROS 可选 IDE 较少，因此理解这些原生工具比依赖 IDE 更重要。此外，理解这些工具是 C/C++ 开发的基本技能；若换岗失去 IDE 或通过 SSH 远程开发，仅依赖 IDE 可能有问题。

掌握基础后，使用 GDB 相当简单。第一步是在要 profile/调试的 ROS 包编译器标志中加入 `-g`。该标志生成 GDB 与 valgrind 可读的调试符号，以指出项目中失败的具体代码行及原因。若不设置该标志，仍可获取 backtrace，但不会提供失败行号。调试完成后请移除该标志，否则会降低运行时性能。

在项目的 `CMakeLists.txt` 中加入以下行即可。若已有 `add_compile_options()`，只需加入 `-g`。然后用 `colcon build --packages-select <package-name>` 重建工作空间，编译可能比平时稍久。

```
add_compile_options(-g)

```

现在可以调试代码了！若非 ROS 项目，此时可能如下启动 GDB 会话并立即运行程序。程序崩溃后会返回 GDB 提示符 `(gdb)`，此时可查看所需信息。但由于 ROS 项目有大量节点配置等，对初学者或不熟悉大量命令行与文件系统的人而言，这不是好选择。

```
gdb ex run --args /path/to/exe/program

```

下面分三种常见 ROS 2 场景说明。请阅读最符合你问题的章节。

## 从节点获取

与非 ROS 示例类似，须在启动 ROS 2 节点前建立 GDB 会话。虽可通过命令行配合 ROS 2 文件系统知识设置，但可使用 Open Robotics 提供的 launch `--prefix` 选项。

`--prefix` 会在 `ros2` 命令之前执行一些代码，以便插入信息。若尝试 `gdb ex run --args ros2 run <pkg> <node>` 作为预备知识中的类比，会发现找不到 `ros2` 命令。更 clever 的做法是 source 工作空间也会因类似原因失败。

与其查找可执行文件安装路径并手动输入，不如使用 `--prefix`。这样可使用熟悉的 `ros2 run` 语法，而不必担心部分 GDB 细节。

```
ros2 run --prefix 'gdb -ex run --args' <pkg> <node> --all-other-launch arguments

```

与前述相同，该 prefix 会启动 GDB 会话并运行请求的节点及所有额外命令行参数。节点应已运行并可能有调试输出。

服务器崩溃后，会出现如下提示符，此时可获取 backtrace：

```
(gdb)

```

在该会话中输入 `backtrace` 即可得到 backtrace，复制备用。例如：

```
(gdb) backtrace
#0  __GI_raise (sig=sig@entry=6) at ../sysdeps/unix/sysv/linux/raise.c:50
#1  0x00007ffff79cc859 in __GI_abort () at abort.c:79
#2  0x00007ffff7c52951 in ?? () from /usr/lib/x86_64-linux-gnu/libstdc++.so.6
#3  0x00007ffff7c5e47c in ?? () from /usr/lib/x86_64-linux-gnu/libstdc++.so.6
#4  0x00007ffff7c5e4e7 in std::terminate() () from /usr/lib/x86_64-linux-gnu/libstdc++.so.6
#5  0x00007ffff7c5e799 in __cxa_throw () from /usr/lib/x86_64-linux-gnu/libstdc++.so.6
#6  0x00007ffff7c553eb in ?? () from /usr/lib/x86_64-linux-gnu/libstdc++.so.6
#7  0x000055555555936c in std::vector<int, std::allocator<int> >::_M_range_check (
    this=0x5555555cfdb0, __n=100) at /usr/include/c++/9/bits/stl_vector.h:1070
#8  0x0000555555558e1d in std::vector<int, std::allocator<int> >::at (this=0x5555555cfdb0,
    __n=100) at /usr/include/c++/9/bits/stl_vector.h:1091
#9  0x000055555555828b in GDBTester::VectorCrash (this=0x5555555cfb40)
    at /home/steve/Documents/nav2_ws/src/gdb_test_pkg/src/gdb_test_node.cpp:44
#10 0x0000555555559cfc in main (argc=1, argv=0x7fffffffc108)
    at /home/steve/Documents/nav2_ws/src/gdb_test_pkg/src/main.cpp:25

```

阅读方式：从底部开始——

- 在 main 函数第 25 行调用 VectorCrash 函数
- 在 VectorCrash 第 44 行，在 Vector 的 `at()` 方法中崩溃，输入为 `100`
- 在 STL vector 第 1091 行的 `at()` 中，因 range check 失败抛出异常而崩溃

阅读 trace 需要练习；一般从底部沿栈向上直到看到崩溃行，再推断原因。完成后在 GDB 中输入 `quit` 退出会话并终止仍在运行的进程。结束时可能询问是否 kill 某些线程，选 yes。

## 从 Launch 文件获取

与非 ROS 示例类似，须在启动 ROS 2 launch 文件前建立 GDB 会话。虽可通过命令行设置，但可复用 `ros2 run` 节点示例的机制，现用于 launch 文件。

在 launch 文件中找到要调试的节点。本节假定 launch 文件仅包含单个节点（可能还有其他信息）。`launch_ros` 包中的 `Node` 函数有 `prefix` 字段，接受 prefix 参数列表。在此插入 GDB 片段，与节点示例有一处不同：使用 `xterm`。`xterm` 会弹出新的终端窗口显示并交互 GDB。原因是 launch 文件处理 `stdin` 有问题（例如按 Control+C 时，是在与 GDB 还是 launch 对话？）。更多信息见 [此 ticket](https://github.com/ros2/launch_ros/issues/165)。下面是调试 SLAM Toolbox 的示例。

```
start_sync_slam_toolbox_node = Node(
    parameters=[
      get_package_share_directory("slam_toolbox") + '/config/mapper_params_online_sync.yaml',
      {'use_sim_time': use_sim_time}
    ],
    package='slam_toolbox',
    executable='sync_slam_toolbox_node',
    name='slam_toolbox',
    prefix=['xterm -e gdb -ex run --args'],
    output='screen')

```

与前述相同，该 prefix 会在 `xterm` 中启动 GDB 会话并运行请求的 launch 文件及所有定义的 launch 参数。

服务器崩溃后，会在 `xterm` 会话中出现如下提示符，此时可获取 backtrace：

```
(gdb)

```

在该会话中输入 `backtrace` 即可得到 backtrace，复制备用。示例 trace 见上一节。

阅读 trace 需要练习；一般从底部沿栈向上直到看到崩溃行，再推断原因。完成后在 GDB 中输入 `quit` 退出会话并终止仍在运行的进程。结束时可能询问是否 kill 某些线程，选 yes。

## 从大型项目获取

多节点 launch 文件略有不同，以便与 GDB 会话交互而不被同一终端的其他日志淹没。因此处理较大 launch 文件时，最好将感兴趣的服务器单独拉出并单独启动。本说明针对 Nav2，但适用于任何包含多节点的一系列 launch 文件的大型项目。

因此，当看到要调查的崩溃时，将该服务器与其他服务器分离是有益的。

若感兴趣的服务器从嵌套 launch 文件启动（例如被 include 的 launch 文件），可执行：

- 在父 launch 文件中注释掉该 launch 文件的 include
- 用 `-g` 标志重新编译相关包以生成调试符号
- 在一个终端启动父 launch 文件
- 在另一终端按 [从 Launch 文件获取](#从-launch-文件获取) 的说明启动该服务器的 launch 文件

或者，若感兴趣的服务器直接在这些文件中启动（例如看到 `Node`、`LifecycleNode` 或在 `ComponentContainer` 内），须将其与其他节点分离：

- 在父 launch 文件中注释掉该节点的 include
- 用 `-g` 标志重新编译相关包以生成调试符号
- 在一个终端启动父 launch 文件
- 在另一终端按 [从节点获取](#从节点获取) 的说明启动该服务器的节点

> **注意**  
> 此情况下，若参数文件先前由 launch 文件提供，可能需要 remap 或提供参数文件。使用 `--ros-args` 可指定新参数文件路径、remap 或名称。所需命令行参数见 [此 ROS 2 教程](https://docs.ros.org/en/rolling/Guides/Node-arguments.html)。

我们理解这可能麻烦，因此可能促使你将每个节点尽可能做成单独 include 的 launch 文件以便调试。示例参数模板：`--ros-args -r __node:=<node_name> --params-file /absolute/path/to/params.yaml`。

服务器崩溃后，会在该服务器专用终端中出现如下提示符，此时可获取 backtrace：

```
(gdb)

```

在该会话中输入 `backtrace` 即可得到 backtrace，复制备用。示例 trace 见第一节。

阅读 trace 需要练习；一般从底部沿栈向上直到看到崩溃行，再推断原因。完成后在 GDB 中输入 `quit` 退出会话并终止仍在运行的进程。结束时可能询问是否 kill 某些线程，选 yes。

## 从 Nav2 Bringup 获取

若要从 nav2 bringup launch 文件直接调试，可执行：

- 在相应 launch 文件中为非组合节点添加 `prefix=['xterm -e gdb -ex run --args']`
- 用 `-g` 标志重新编译相关包以生成调试符号
- 使用 `ros2 launch nav2_bringup tb3_simulation_launch.py use_composition:=False` 正常启动。会打开单独的 xterm 窗口，其中感兴趣进程在 gdb 中运行

> **注意**  
> 关闭 composition 会严重影响性能。若对你很重要，请遵循「从大型项目获取」一节。

服务器崩溃后，会在 xterm 窗口中出现如下提示符，此时可获取 backtrace：

```
(gdb)

```

在该会话中输入 `backtrace` 即可得到 backtrace，复制备用。示例 trace 见第一节。

阅读 trace 需要练习；一般从底部沿栈向上直到看到崩溃行，再推断原因。完成后在 GDB 中输入 `quit` 退出会话并终止仍在运行的进程。结束时可能询问是否 kill 某些线程，选 yes。

## 崩溃时自动 backtrace

[backward-cpp](https://github.com/bombela/backward-cpp) 库提供美观的 stack trace，[backward_ros](https://github.com/pal-robotics/backward_ros/tree/foxy-devel) 包装器简化了集成。

Navigation2 包预编译时包含 backward_ros，因此进程崩溃时可自动获得 backtrace。日志会在崩溃时包含 backtrace。不再只是简单错误日志，例如：

```
[planner_server-13] [INFO] [1754377648.634265021] [planner_server]: Computing path to goal....
[ERROR] [planner_server-13]: process has died [pid 165734, exit code -11, cmd '/opt/overlay_ws/src/navigation2/install/nav2_planner/lib/nav2_planner/planner_server --ros-args --log-level info --ros-args -r __node:=planner_server -r __ns:=/ -p use_sim_time:=True --params-file /tmp/launch_params_ou47e26i -r /tf:=tf -r /tf_static:=tf_static'].

```

你会得到更详细的带 backtrace 的输出，有助于定位崩溃来源：

```
[planner_server-13] [INFO] [1754463292.960594359] [planner_server]: Computing path to goal....
[planner_server-13] Stack trace (most recent call last) in thread 130805:
[planner_server-13] #11   Object "/usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2", at 0xffffffffffffffff, in
[planner_server-13] #10   Object "/usr/lib/x86_64-linux-gnu/libc.so.6", at 0x7509de004c3b, in
[planner_server-13] #9    Object "/usr/lib/x86_64-linux-gnu/libc.so.6", at 0x7509ddf77aa3, in
[planner_server-13] #8    Object "/usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.33", at 0x7509de207db3, in
[planner_server-13] #7    Object "/opt/overlay_ws/src/navigation2/install/nav2_planner/lib/libplanner_server_core.so", at 0x7509de887ee7, in std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<nav2::SimpleActionServer<nav2_msgs::action::ComputePathToPose>::handle_accepted(std::shared_ptr<rclcpp_action::ServerGoalHandle<nav2_msgs::action::ComputePathToPose> >)::{lambda()#1}> >, void>::_M_run()
[planner_server-13] #6    Object "/usr/lib/x86_64-linux-gnu/libc.so.6", at 0x7509ddf7ced2, in
[planner_server-13] #5    Object "/opt/overlay_ws/src/navigation2/install/nav2_planner/lib/libplanner_server_core.so", at 0x7509de8825cc, in std::__future_base::_State_baseV2::_M_do_set(std::function<std::unique_ptr<std::__future_base::_Result_base, std::__future_base::_Result_base::_Deleter> ()>*, bool*)
[planner_server-13] #4    Object "/opt/overlay_ws/src/navigation2/install/nav2_planner/lib/libplanner_server_core.so", at 0x7509de8bd380, in std::_Function_handler<std::unique_ptr<std::__future_base::_Result_base, std::__future_base::_Result_base::_Deleter> (), std::__future_base::_Task_setter<std::unique_ptr<std::__future_base::_Result<void>, std::__future_base::_Result_base::_Deleter>, std::thread::_Invoker<std::tuple<nav2::SimpleActionServer<nav2_msgs::action::ComputePathToPose>::handle_accepted(std::shared_ptr<rclcpp_action::ServerGoalHandle<nav2_msgs::action::ComputePathToPose> >)::{lambda()#1}> >, void> >::_M_invoke(std::_Any_data const&)
[planner_server-13] #3    Object "/opt/overlay_ws/src/navigation2/install/nav2_planner/lib/libplanner_server_core.so", at 0x7509de8bc2f4, in nav2::SimpleActionServer<nav2_msgs::action::ComputePathToPose>::work()
[planner_server-13] #2    Object "/opt/overlay_ws/src/navigation2/install/nav2_planner/lib/libplanner_server_core.so", at 0x7509de87b798, in nav2_planner::PlannerServer::computePlan()
[planner_server-13] #1    Object "/opt/overlay_ws/src/navigation2/install/nav2_planner/lib/libplanner_server_core.so", at 0x7509de873ce4, in nav2_planner::PlannerServer::publishPlan(nav_msgs::msg::Path_<std::allocator<void> > const&)
[planner_server-13] #0    Object "/opt/ros/rolling/lib/librclcpp_lifecycle.so", at 0x7509de62bf94, in rclcpp_lifecycle::SimpleManagedEntity::is_activated() const
[planner_server-13] Segmentation fault (Address not mapped to object [0x8])
[ERROR] [planner_server-13]: process has died [pid 129889, exit code -11, cmd '/opt/overlay_ws/src/navigation2/install/nav2_planner/lib/nav2_planner/planner_server --ros-args --log-level info --ros-args -r __node:=planner_server -r __ns:=/ -p use_sim_time:=True --params-file /tmp/launch_params_apyru5sq -r /tf:=tf -r /tf_static:=tf_static'].

```

使用 RelWithDebInfo 或 Debug 构建配置编译 Nav2 可获得更详细的 backtrace，包括行号、文件名及相关代码块：

```
[planner_server-13] [INFO] [1754377736.955537475] [planner_server]: Computing path to goal....
[planner_server-13] Stack trace (most recent call last) in thread 173639:
[planner_server-13] #11   Object "/usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2", at 0xffffffffffffffff, in
[planner_server-13] #10   Object "/usr/lib/x86_64-linux-gnu/libc.so.6", at 0x795ea7ac8c3b, in
[planner_server-13] #9    Object "/usr/lib/x86_64-linux-gnu/libc.so.6", at 0x795ea7a3baa3, in

⋮

[planner_server-13] #2    Source "/opt/overlay_ws/src/navigation2/nav2_planner/src/planner_server.cpp", line 546, in computePlan [0x795ea8344363]
[planner_server-13]         543:     }
[planner_server-13]         544:
[planner_server-13]         545:     // Publish the plan for visualization purposes
[planner_server-13]       > 546:     publishPlan(result->path);
[planner_server-13]         547:
[planner_server-13]         548:     auto cycle_duration = this->now() - start_time;
[planner_server-13]         549:     result->planning_time = cycle_duration;
[planner_server-13] #1    Source "/opt/overlay_ws/src/navigation2/nav2_planner/src/planner_server.cpp", line 640, in publishPlan [0x795ea833df4a]
[planner_server-13]         637:   auto msg = std::make_unique<nav_msgs::msg::Path>(path);
[planner_server-13]         638:   RCLCPP_WARN(get_logger(), "Publishing plan with %zu poses", path.poses.size());
[planner_server-13]         639:   plan_publisher_.reset();
[planner_server-13]       > 640:   if (plan_publisher_->is_activated() && plan_publisher_->get_subscription_count() > 0) {
[planner_server-13]         641:     plan_publisher_->publish(std::move(msg));
[planner_server-13]         642:   }
[planner_server-13]         643: }
[planner_server-13] #0    Object "/opt/ros/rolling/lib/librclcpp_lifecycle.so", at 0x795ea80f1f94, in rclcpp_lifecycle::SimpleManagedEntity::is_activated() const
[planner_server-13] Segmentation fault (Address not mapped to object [0x8])
[ERROR] [planner_server-13]: process has died [pid 172784, exit code -11, cmd '/opt/overlay_ws/src/navigation2/install/nav2_planner/lib/nav2_planner/planner_server --ros-args --log-level info --ros-args -r __node:=planner_server -r __ns:=/ -p use_sim_time:=True --params-file /tmp/launch_params_px13xl6j -r /tf:=tf -r /tf_static:=tf_static'].

```

若要在自有包中启用自动 backtrace，只需添加 `backward_ros` 依赖并在 CMakeLists 中 `find_package`，backward 库将注入所有可执行文件与库。

> **注意**  
> 目前 backward_ros 因 rclcpp 缺少支持而无法与 ComposedNodes 配合工作。在该 [issue](https://github.com/ros2/rclcpp/issues/2396) 解决前，须禁用 composition 启动 Nav2 栈（例如 `use_composition:=False` launch 参数）才能获得自动 backtrace。
