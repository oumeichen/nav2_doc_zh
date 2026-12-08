# 使用速度限制导航

> 原文：[Navigating with Speed Limits](https://docs.nav2.org/tutorials/docs/navigation2_with_speed_filter.html)  
> 所属：[General Tutorials](../index.md)

- [概述](#overview)
- [环境要求](#requirements)
- [教程步骤](#tutorial-steps)

[▶ 观看视频](https://www.youtube.com/watch?v=gKDsBsbIem4)

## 概述 {#overview}

本教程展示如何简单利用 Speed Filter，该过滤器用于限制地图上标记的速度限制区域内机器人的最大速度。此功能由 `SpeedFilter` costmap 过滤器插件覆盖，本文档将启用并使用它。

## 环境要求 {#requirements}

假设已本地安装或构建 ROS 2、Gazebo 和 TurtleBot4 包。请确保 Nav2 项目也已按 [Build and Install](../../development-guides/01_build_and_install/index.md) 本地构建。

## 教程步骤 {#tutorial-steps}

### 1. 准备过滤器掩码 {#prepare-filter-mask}

如 [Navigation Concepts](../../concepts/index.md) 所述，任何 Costmap Filter（包括 Speed Filter）都读取过滤器掩码文件中标记的数据。过滤器掩码的所有信息、类型、详细结构及制作方法见 [Navigating with Keepout Zones](13_navigation2_with_keepout_filter.md) 教程的「1. 准备过滤器掩码」章节。Speed Filter 过滤器掩码绘制原则与 Keepout Filter 相同（在地图上标注所需区域），但 `OccupancyGrid` 掩码值含义不同：这些值编码地图上对应单元的速度限制。

解码方式如下。已知 `OccupancyGrid` 值属于 `[0..100]` 范围。对于 Speed Filter，`0` 值表示掩码零值单元对应区域无速度限制。`[1..100]` 范围的值按以下公式线性转换为速度限制值：

```
speed_limit = filter_mask_data * multiplier + base;

```

其中：

- `filter_mask_data` 是掩码对应单元上应限制最大速度的 `OccupancyGrid` 值。
- `base` 和 `multiplier` 是从 Costmap Filter Info Server 发布的 `nav2_msgs/CostmapFilterInfo` 消息中获取的系数（见下一章）。

解码后的 `speed_limit` 值有两种含义之一：

- 以最大机器人速度百分比表示的速度限制。
- 以绝对值表示的速度限制（如 `m/s`）。

Speed Filter 使用的含义从 `nav2_msgs/CostmapFilterInfo` 消息读取。本教程使用第一种类型，即以最大机器人速度百分比表示的速度限制。

> **注意**
>
> 对于以百分比表示的速度限制，`speed_limit` 将直接作为 `[0..100]` 范围的百分比使用，而非 `[0.0..1.0]` 范围。

以 PGM/PNG/BMP 格式创建新图像：从 Nav2 仓库复制 [depot.pgm](https://github.com/ros-navigation/navigation2/blob/main/nav2_bringup/maps/depot.pgm) 主地图到新文件 `depot_speed.pgm`。在常用栅格图像编辑器中打开 `depot_speed.pgm`，用灰色填充速度限制区域。示例中较暗颜色表示更高速度限制：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_speed_filter/assets/drawing_speed_mask.png" alt="drawing_speed_mask.png" width="800">

区域「A」填充 `25%` 灰色，区域「B」填充 `50%` 灰色，即速度限制在区域「A」为最大允许速度的 `100% - 25% = 75%`，在区域「B」为 `100% - 50% = 50%`。

我们将使用 `scale` 地图模式且无阈值。此模式下较暗颜色具有更高 `OccupancyGrid` 值。例如区域「B」为 `50%` 灰色时，`OccupancyGrid` 数据等于 `50`。为达到目标，需选择 `base = 100.0` 和 `multiplier = -1.0`，这将反转 `OccupancyGrid` 值尺度。yaml 文件中未选择阈值（`free_thresh`、`occupied_thresh`）：以便从过滤器掩码亮度值到速度限制百分比进行 1:1 全范围转换。

> **注意**
>
> 这是 `base` 和 `multiplier` 的典型但非强制选择。例如可选择 `raw` 地图模式，此时颜色亮度直接转换为 `OccupancyGrid` 值。以 `raw` 模式保存的掩码，`base` 和 `multiplier` 应分别为 `0.0` 和 `1.0`。

另一要点：不必使用整个 `[0..100]` 百分比尺度。`base` 和 `multiplier` 系数可选择使速度限制值位于百分比范围中间某处。例如 `base = 40.0`、`multiplier = 0.1` 将给出 `[40.0%..50.0%]` 范围、步长 `0.1%` 的速度限制。这对 fine tuning 可能有用。

所有速度限制区域填充完成后，保存 `depot_speed.pgm` 图像。

与其他地图一样，过滤器掩码需要自己的 YAML 元数据文件。复制 [depot.yaml](https://github.com/ros-navigation/navigation2/blob/main/nav2_bringup/maps/tb3_sandbox.yaml) 为 `speed_mask.yaml`。打开 `speed_mask.yaml` 并按下方更新字段（如前所述，`scale` 模式要使用完整颜色亮度范围，应无阈值：`free_thresh = 0.0` 且 `occupied_thresh = 1.0`）：

```
image: depot.pgm
->
image: depot_speed.pgm

mode: trinary
->
mode: scale

occupied_thresh: 0.65
free_thresh: 0.25
->
occupied_thresh: 1.0
free_thresh: 0.0

```

由于 Costmap2D 不支持朝向，`origin` 向量的第三个「yaw」分量必须为零（例如：`origin: [1.25, -5.18, 0.0]`）。保存 `speed_mask.yaml`，新过滤器掩码即可使用。

> **注意**
>
> 世界地图本身和过滤器掩码可有不同尺寸、原点和分辨率（例如过滤器掩码覆盖较小区域，或一个掩码重复使用多次，如标注酒店相同形状房间的速度限制区）。此情况下还需修正 YAML 中的 `resolution` 和 `origin` 字段。本示例使用主地图作为基础，但非必须。

### 2. 配置 Costmap Filter Info Publisher Server {#configure-costmap-filter-info-publisher-server}

每个 costmap 过滤器以 `nav2_msgs/CostmapFilterInfo` 类型消息读取传入元信息（如过滤器类型或数据转换系数）。这些消息由 [Costmap Filter Info Publisher Server](https://github.com/ros-navigation/navigation2/tree/main/nav2_map_server/src/costmap_filter_info) 发布。该服务器作为 lifecycle 节点运行。根据[设计文档](https://github.com/ros-navigation/navigation2/blob/main/doc/design/CostmapFilters_design.pdf)，`nav2_msgs/CostmapFilterInfo` 消息与 `OccupancyGrid` 过滤器掩码话题成对发布。因此，除 Costmap Filter Info Publisher Server 外，还需启用配置为发布过滤器掩码的新 Map Server 实例。

要在配置中启用 Speed Filter，两个服务器都应在 Python launch 文件中作为 lifecycle 节点启用。例如可如下所示，也可作为 Composition Nodes 添加到 Navigation Component Container：

```
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, GroupAction, SetEnvironmentVariable
from launch.conditions import IfCondition
from launch.substitutions import LaunchConfiguration, PythonExpression
from launch_ros.actions import LoadComposableNodes, Node, PushROSNamespace, SetParameter
from launch_ros.descriptions import ComposableNode, ParameterFile
from nav2_common.launch import LaunchConfigAsBool, RewrittenYaml

def generate_launch_description() -> LaunchDescription:
    # Get the launch directory
    bringup_dir = get_package_share_directory('nav2_bringup')

    namespace = LaunchConfiguration('namespace')
    speed_mask_yaml_file = LaunchConfiguration('speed_mask')
    use_sim_time = LaunchConfigAsBool('use_sim_time')
    autostart = LaunchConfigAsBool('autostart')
    params_file = LaunchConfiguration('params_file')
    use_composition = LaunchConfigAsBool('use_composition')
    container_name = LaunchConfiguration('container_name')
    container_name_full = (namespace, '/', container_name)
    use_respawn = LaunchConfigAsBool('use_respawn')
    use_speed_zones = LaunchConfigAsBool('use_speed_zones')
    log_level = LaunchConfiguration('log_level')

    lifecycle_nodes = ['speed_filter_mask_server', 'speed_costmap_filter_info_server']

    # Map fully qualified names to relative ones so the node's namespace can be prepended.
    remappings = [('/tf', 'tf'), ('/tf_static', 'tf_static')]

    yaml_substitutions = {
        'SPEED_ZONE_ENABLED': use_speed_zones,
    }

    configured_params = ParameterFile(
        RewrittenYaml(
            source_file=params_file,
            root_key=namespace,
            param_rewrites={},
            value_rewrites=yaml_substitutions,
            convert_types=True,
        ),
        allow_substs=True,
    )

    stdout_linebuf_envvar = SetEnvironmentVariable(
        'RCUTILS_LOGGING_BUFFERED_STREAM', '1'
    )

    declare_namespace_cmd = DeclareLaunchArgument(
        'namespace', default_value='', description='Top-level namespace'
    )

    declare_speed_mask_yaml_cmd = DeclareLaunchArgument(
        'speed_mask',
        default_value='',
        description='Full path to speed mask yaml file to load',
    )

    declare_use_sim_time_cmd = DeclareLaunchArgument(
        'use_sim_time',
        default_value='false',
        description='Use simulation (Gazebo) clock if true',
    )

    declare_params_file_cmd = DeclareLaunchArgument(
        'params_file',
        default_value=os.path.join(bringup_dir, 'params', 'nav2_params.yaml'),
        description='Full path to the ROS2 parameters file to use for all launched nodes',
    )

    declare_use_composition_cmd = DeclareLaunchArgument(
        'use_composition',
        default_value='False',
        description='Use composed bringup if True',
    )

    declare_container_name_cmd = DeclareLaunchArgument(
        'container_name',
        default_value='nav2_container',
        description='the name of container that nodes will load in if use composition',
    )

    declare_use_respawn_cmd = DeclareLaunchArgument(
        'use_respawn',
        default_value='False',
        description='Whether to respawn if a node crashes. Applied when composition is disabled.',
    )

    declare_use_speed_zones_cmd = DeclareLaunchArgument(
        'use_speed_zones', default_value='True',
        description='Whether to enable speed zones or not'
    )

    declare_log_level_cmd = DeclareLaunchArgument(
        'log_level', default_value='info', description='log level'
    )

    load_nodes = GroupAction(
        condition=IfCondition(PythonExpression(['not ', use_composition])),
        actions=[
            PushROSNamespace(namespace),
            SetParameter('use_sim_time', use_sim_time),
            Node(
                condition=IfCondition(use_speed_zones),
                package='nav2_map_server',
                executable='map_server',
                name='speed_filter_mask_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params, {'yaml_filename': speed_mask_yaml_file}],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                condition=IfCondition(use_speed_zones),
                package='nav2_map_server',
                executable='costmap_filter_info_server',
                name='speed_costmap_filter_info_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                package='nav2_lifecycle_manager',
                executable='lifecycle_manager',
                name='lifecycle_manager_speed_zone',
                output='screen',
                arguments=['--ros-args', '--log-level', log_level],
                parameters=[{'autostart': autostart}, {'node_names': lifecycle_nodes}],
            ),
        ],
    )
    # LoadComposableNode for map server twice depending if we should use the
    # value of map from a CLI or launch default or user defined value in the
    # yaml configuration file. They are separated since the conditions
    # currently only work on the LoadComposableNodes commands and not on the
    # ComposableNode node function itself
    load_composable_nodes = GroupAction(
        condition=IfCondition(use_composition),
        actions=[
            PushROSNamespace(namespace),
            SetParameter('use_sim_time', use_sim_time),
            LoadComposableNodes(
                target_container=container_name_full,
                condition=IfCondition(use_speed_zones),
                composable_node_descriptions=[
                    ComposableNode(
                        package='nav2_map_server',
                        plugin='nav2_map_server::MapServer',
                        name='speed_filter_mask_server',
                        parameters=[
                            configured_params,
                            {'yaml_filename': speed_mask_yaml_file}
                        ],
                        remappings=remappings,
                    ),
                    ComposableNode(
                        package='nav2_map_server',
                        plugin='nav2_map_server::CostmapFilterInfoServer',
                        name='speed_costmap_filter_info_server',
                        parameters=[configured_params],
                        remappings=remappings,
                    ),
                ],
            ),

            LoadComposableNodes(
                target_container=container_name_full,
                composable_node_descriptions=[
                    ComposableNode(
                        package='nav2_lifecycle_manager',
                        plugin='nav2_lifecycle_manager::LifecycleManager',
                        name='lifecycle_manager_speed_zone',
                        parameters=[
                            {'autostart': autostart, 'node_names': lifecycle_nodes}
                        ],
                    ),
                ],
            ),
        ],
    )

    # Create the launch description and populate
    ld = LaunchDescription()

    # Set environment variables
    ld.add_action(stdout_linebuf_envvar)

    # Declare the launch options
    ld.add_action(declare_namespace_cmd)
    ld.add_action(declare_speed_mask_yaml_cmd)
    ld.add_action(declare_use_sim_time_cmd)
    ld.add_action(declare_params_file_cmd)
    ld.add_action(declare_use_composition_cmd)
    ld.add_action(declare_container_name_cmd)
    ld.add_action(declare_use_respawn_cmd)
    ld.add_action(declare_use_speed_zones_cmd)
    ld.add_action(declare_log_level_cmd)

    # Add the actions to launch all of the map modifier nodes
    ld.add_action(load_nodes)
    ld.add_action(load_composable_nodes)

    return ld

```

其中 `params_file` 变量应设为包含 Costmap Filter Info Publisher Server 和 Map Server 节点 ROS 参数的 YAML 文件。这些参数及其含义见 [Map Server](https://docs.nav2.org/configuration/packages/configuring-map-server.html#configuring-map-server) 页面。`params_file` 示例如下：

```
speed_filter_mask_server:
  ros__parameters:
    topic_name: "speed_filter_mask"
    # yaml_filename: ""

speed_costmap_filter_info_server:
  ros__parameters:
    type: 1
    filter_info_topic: "speed_costmap_filter_info"
    mask_topic: "speed_filter_mask"
    base: 100.0
    multiplier: -1.0

```

请注意：

- 对于 Speed Filter，以最大速度百分比设置速度限制时，costmap 过滤器 `type` 应设为 `1`。所有可能的 costmap 过滤器类型见 [Map Server](https://docs.nav2.org/configuration/packages/configuring-map-server.html#configuring-map-server) 页面。
- 过滤器掩码话题名在 Costmap Filter Info Publisher Server 的 `mask_topic` 参数与 Map Server 的 `topic_name` 参数中必须相同。
- 如上一章所述，本教程示例中 `base` 和 `multiplier` 应分别设为 `100.0` 和 `-1.0`。

### 3. 启用 Speed Filter {#enable-speed-filter}

Costmap Filters 是 Costmap2D 插件。可在 `nav2_params.yaml` 的 `plugins` 参数中添加 `speed_filter` 以启用 `SpeedFilter` 插件。Speed Filter 插件应定义以下参数：

- `plugin`：插件类型。此处为 `nav2_costmap_2d::SpeedFilter`。
- `filter_info_topic`：过滤器信息话题名。必须与上一章 Costmap Filter Info Publisher Server 的 `filter_info_topic` 参数相同。
- `speed_limit_topic`：发布速度限制的话题名。

`SpeedFilter` 支持的完整参数列表见 [Speed Filter Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/speed_filter.html#speed-filter) 页面。

可将插件放在 `nav2_params.yaml` 的 `global_costmap` 部分以将速度限制掩码应用于全局 costmap，或放在 `local_costmap` 以应用于局部 costmap。但 `SpeedFilter` 插件绝不应同时在全局和局部 costmap 上启用，否则可能在速度限制边界产生不期望的多次「速度限制」-「无限制」消息链，导致机器人 jerk 或其他不可预测行为。

本教程将为全局 costmap 启用 Speed Filter。使用以下配置：

```
global_costmap:
  global_costmap:
    ros__parameters:
      ...
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      filters: ["speed_filter"]
      ...
      speed_filter:
        plugin: "nav2_costmap_2d::SpeedFilter"
        enabled: True
        filter_info_topic: "speed_costmap_filter_info"
        speed_limit_topic: "speed_limit"

```

如[设计文档](https://github.com/ros-navigation/navigation2/blob/main/doc/design/CostmapFilters_design.pdf)所述，Speed Filter 发布针对 Controller Server 的速度限制[消息](https://github.com/ros-navigation/navigation2/blob/main/nav2_msgs/msg/SpeedLimit.msg)，以便在需要时限制机器人最大速度。Controller Server 有 `speed_limit_topic` ROS 参数，应与 `speed_filter` 插件中的值相同。map server 中的此话题也可用于速度限制区域以外的任意数量其他速度限制应用，例如根据载荷质量动态调整最大速度。

将 Controller Server 的 `speed_limit_topic` 参数设为与 `speed_filter` 插件相同的值：

```
controller_server:
  ros__parameters:
    ...
    speed_limit_topic: "speed_limit"

```

### 4. 运行 Nav2 栈 {#run-nav2-stack}

Speed Filter 的即用型独立 Python launch 脚本、ROS 参数 YAML 文件和过滤器掩码示例可在 [nav2_bringup](https://github.com/ros-navigation/navigation2/tree/main/nav2_bringup) 目录中找到。运行演示只需：

```
ros2 launch nav2_bringup tb4_simulation_launch.py

```

为更好可视化速度过滤器掩码，在 RViz 左侧 `Displays` 面板展开 `Map`，将 `Topic` 从 `/map` 改为 `/speed_filter_mask`。
将目标设在速度限制区域后方，检查过滤器是否正常工作：机器人穿过速度限制区域时应减速。效果可能如下：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_speed_filter/assets/speed_global.png" alt="speed_global.png" width="800">

### 5. 可选：启用路径前瞻 {#optional-enable-path-lookahead}

默认情况下，Speed Filter 应用机器人正下方单元的速度限制。这意味着速度限制仅在机器人已进入速度限制区后发布一次，controller 负责 deceleration。多数情况下这已足够。

若应用要求机器人在跨越区域边界时已处于（或接近）限制速度，例如进入仓库低速通道时，可启用 path lookahead 模式。此模式下，过滤器在速度相关窗口内沿规划路径采样位姿，并应用窗口内找到的最严格速度限制。这使机器人可在到达区域前开始 deceleration。

要启用，在 `speed_filter` 插件配置中设置 `enable_path_lookahead: true`：

```
global_costmap:
  global_costmap:
    ros__parameters:
      ...
      speed_filter:
        plugin: "nav2_costmap_2d::SpeedFilter"
        enabled: True
        filter_info_topic: "speed_costmap_filter_info"
        speed_limit_topic: "speed_limit"
        enable_path_lookahead: true
        max_decel: -0.5
        min_lookahead: 0.3
        max_lookahead: 5.0
        path_topic: "plan"
        odom_topic: "odom"

```

前瞻距离根据机器人当前速度使用 `d = v² / (2·|max_decel|)` 计算，限制在 `[min_lookahead, max_lookahead]` 内。将 `max_decel` 设为匹配机器人舒适 deceleration，使前瞻窗口 sized 用于在区域边界停止。完整参数参考见 [Speed Filter Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/speed_filter.html#speed-filter) 配置页面。

[▶ 观看视频](https://www.youtube.com/watch?v=zxl1rGuIhu8)

> **注意**
>
> 更多示例和额外上下文，请参阅 Navigation2 教程 [nav2_costmap_filters_demo](https://github.com/ros-navigation/navigation2_tutorials/tree/rolling/nav2_costmap_filters_demo)
