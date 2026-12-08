# 在 ROS 2 / Nav2 中进行 Profiling

> 原文：[Profiling in ROS 2 / Nav2](https://docs.nav2.org/tutorials/docs/get_profile.html)  
> 所属：[General Tutorials](../index.md)

## 概述

本文说明在 ROS 2 / Nav2 中进行应用 profiling 的一种方法。profiling 旨在生成可分析的文件，以查看程序执行期间计算时间与资源消耗在何处。这有助于确定瓶颈及可改进之处。

以下步骤说明如何修改 Nav2 栈，在需要更好理解某服务器/算法行为时获取 profiling 信息。本教程适用于仿真与实体机器人。

## 预备知识

本教程使用 `Valgrind` 工具集中的 callgrind 与 `kcachegrind`。Valgrind 用于获取程序的 profiling 信息，kcachegrind 用于可视化与解读该信息以进行有效分析。

因此须安装它们：

```
sudo apt install valgrind kcachegrind

```

更多信息见 [Valgrind 手册](https://valgrind.org/docs/manual/cl-manual.html)，包括可指定更多信息的其他 valgrind 参数。

一般而言，使用 valgrind 需要以调试信息编译。可通过传递 `-g` 作为编译选项，或将 `CMAKE_BUILD_TYPE` 设为 `Debug` 或 `RelWithDebInfo`。然后用 valgrind 运行程序以捕获运行时统计，供后续分析。这些统计保存在 `callgrind.out.XXX` 文件中，后缀为进程 PID。kcachegrind 用于可视化与分析程序执行结果。

```
# CMakeLists.txt
add_compile_options(-g)

```

```
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo

```

```
valgrind --tool=callgrind [your-program] [program options]

kcachegrind callgrind.out.XXX

```

## 从节点进行 Profile

与通用示例类似，对给定节点须以 debug 标志编译，以便 Valgrind 捕获 profiling 信息。可从命令行轻松完成。注意使用 `--packages-select` 仅对要 profile 的包编译该标志。

```
colcon build --packages-select <packages of interest> --cmake-args -DCMAKE_BUILD_TYPE=RelWithDebInfo

```

可选地，可在要 profile 的包的 `CMakeLists.txt` 中加入以下行。当工作空间有许多包但希望单次 `colcon build` 仅对子集以调试信息编译时，这可能更 preferable。

若希望 profile 插件的运行时结果，须同时添加到宿主服务器与插件包。

```
add_compile_options(-pg)

```

无论采用哪种编译方式，该节点应在独立终端运行以与系统其余部分隔离。因此不应与其他节点组合在同一进程。通过命令行用 valgrind 运行 ROS 2 节点：

```
ros2 run --prefix 'valgrind --tool=callgrind' <pkg> <node> --all-other-launch arguments

```

例如 profile 加载特定 controller 插件的 controller server。`nav2_controller` 与感兴趣的插件包均须以 debug 标志编译。下面示例运行带 remap 话题与参数文件路径的 ROS 2 节点：

```
ros2 run --prefix 'valgrind --tool=callgrind' nav2_controller controller_server --ros-args -r __node:=controller_server -r cmd_vel:=cmd_vel_nav --params-file /path/to/nav2_bringup/params/nav2_params.yaml

```

收集足够数据后，用 Control+C 干净退出进程。

## 从 Launch 文件进行 Profile

与节点示例类似，从 launch 文件 profile 节点时也须以 debug 标志编译。可在 launch 文件内通过 launch prefix 完成与命令行相同的 valgrind 调用。

与之前示例相同，这是在 launch 文件内启动 `controller_server` 节点的方式：

```
start_controller_server_node = Node(
    parameters=[
      get_package_share_directory("nav2_bringup") + '/params/nav2_params.yaml',
      {'use_sim_time': use_sim_time}
    ],
    package='nav2_controller',
    executable='controller_server',
    name='controller_server',
    prefix=['xterm -e valgrind --tool=callgrind'],
    output='screen')

```

与之前一样，应将进程与其他节点隔离。因此 profile 特定节点时不应在此 launch 文件中运行其他节点，也不应使用节点 composition。

收集足够数据后，用 Control+C 干净退出进程。

## 从 Nav2 Bringup 进行 Profile

由于 Nav2 bringup 每个 launch 文件有多个节点（且 `use_composition=true` 时每个进程也有多个节点），须将感兴趣的节点与系统其余部分分离。如前所述，隔离后可在 launch 文件或命令行节点中轻松运行以收集 callgrind 信息。

Nav2 内步骤如下：

- 从 `navigation_launch.py` 移除服务器节点，同时从组合与非组合选项中移除
- 在单独的 launch 文件或使用 `ros2 run` CLI，按上文说明启动要 profile 的节点
- 照常启动缺少该节点的 Nav2
- 数据收集完成后 Control+C，干净结束 profile 进程与其余导航

重要的是 profile 节点须在 Nav2 之前启动，以便接收 lifecycle manager 的启动信号并完成状态转换。

## 解读结果

无论通过节点、launch 文件、Nav2 或其他方式获得 `callgrind` 结果，现在可用 profiler 分析结果以识别瓶颈或改进点。使用 `kcachegrind`：

```
kcachegrind callgrind.out.XXX

```

应打开如下窗口。左侧显示所有调用及其与子函数相对计算时间占比。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/get_profile/assets/kcachegrind.png" alt="kcachegrind.png" width="800">

若在左侧边栏选择顶层条目，再在右侧工作区底部选择「Call Graph」，应显示计算时间花费的方法调用图。这对找出耗时最多的方法特别有帮助。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/get_profile/assets/call_graph.png" alt="call_graph.png" width="800">
