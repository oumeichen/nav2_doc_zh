# 使用禁入区导航

> 原文：[Navigating with Keepout Zones](https://docs.nav2.org/tutorials/docs/navigation2_with_keepout_filter.html)  
> 所属：[General Tutorials](../index.md)

- [概述](#overview)
- [环境要求](#requirements)
- [教程步骤](#tutorial-steps)

[▶ 观看视频](https://www.youtube.com/watch?v=iVteYQR5IYQ)

## 概述 {#overview}

本教程展示如何在工业环境和仓库中简单利用机器人不可进入的禁入/安全区，以及机器人应沿用的优选通道。所有功能由 `KeepoutFilter` costmap 过滤器插件覆盖，本文档将启用并使用它。

## 环境要求 {#requirements}

假设已本地安装或构建 ROS 2、Gazebo 和 TurtleBot4 包。请确保 Nav2 项目也已按 [Build and Install](../../development-guides/01_build_and_install/index.md) 本地构建。

## 教程步骤 {#tutorial-steps}

### 1. 准备过滤器掩码 {#prepare-filter-mask}

如 [Navigation Concepts](../../concepts/index.md) 所述，任何 Costmap Filter（包括 Keepout Filter）都读取过滤器掩码文件中标记的数据。过滤器掩码是 usual Nav2 2D 地图，通过 PGM、PNG 或 BMP 栅格文件分发，元数据包含在 YAML 文件中。以下步骤说明如何制作新过滤器掩码：

以 PGM/PNG/BMP 格式创建新图像：从 Nav2 仓库复制 [depot.pgm](https://github.com/ros-navigation/navigation2/blob/main/nav2_bringup/maps/depot.pgm) 主地图（用于世界仿真）到新文件 `depot_keepout.pgm`。

在常用栅格图像编辑器中打开 `depot_keepout.pgm`（例如 GIMP）。掩码上每个像素的亮度表示你要使用的特定 costmap 过滤器的编码信息。每个像素的颜色亮度属于 `[0..255]` 范围（或百分比尺度的 `[0..100]`），其中 `0` 表示黑色，`255` 表示白色。术语「暗度」（darkness）理解为亮度的 exact opposite。即 `color_darkness = 100% - color_lightness`。

在 GIMP 中，亮度通过颜色分量值（如百分比尺度的 `R`）表达，可通过颜色工具中移动 `L` 滑块设置：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_keepout_filter/assets/ligtness_in_GIMP.png" alt="ligtness_in_GIMP.png" width="800">

传入掩码文件由 Map Server 读取并转换为 `[0..100]` 范围的 `OccupancyGrid` 值（`0` 表示自由单元，`100` 表示占用，中间值表示占用程度不同），或等于 `-1` 表示未知。Nav2 栈中每张地图有 `mode` 属性，可为 `trinary`、`scale` 或 `raw`。根据所选 `mode`，PGM/PNG/BMP 的颜色亮度按以下原则转换为 `OccupancyGrid`：

- `trinary`（默认模式）：暗度 >= `occupied_thresh` 表示地图占用（`100`）。暗度 <= `free_thresh` 表示地图自由（`0`）。中间值表示地图上未知状态（`-1`）。
- `scale`：Alpha < `1.0` 表示未知。暗度 >= `occupied_thresh` 表示地图占用（`100`）。暗度 <= `free_thresh` 表示地图自由（`0`）。中间值线性插值到 `[0..100]` 范围最近整数。
- `raw`：亮度 = `0`（暗色）表示地图自由（`0`）。亮度 = `100`（绝对值）表示地图占用（`100`）。中间值 `OccupancyGrid` 值 = 亮度。亮度 >= `101` 表示未知（`-1`）。

其中 `free_thresh` 和 `occupied_thresh` 阈值以最大亮度/暗度级别（`255`）的百分比表示。地图模式和阈值放在 YAML 元数据文件的 `mode`、`free_thresh` 和 `occupied_thresh` 字段中。

> **注意**
>
> YAML 元数据文件还有 `negate` 参数。默认 `false`。设为 `true` 时，较黑像素视为自由，较白像素视为占用。此时 `trinary` 和 `scale` 模式应计算颜色亮度而非暗度。`negate` 对 `raw` 模式无影响。

对于 Keepout Filter，`OccupancyGrid` 值与对应单元区域的可通行性成正比：值越高表示越不可通行。占用值的单元覆盖禁入区，机器人永远不会进入或穿过。`KeepoutFilter` 也可通过将 `OccupancyGrid` 设为 `[1-99]` 非占用值作为「加权区域层」。机器人允许在这些区域移动，但 presence 会「undesirable」（值越高，planner 越早尝试让机器人离开）。

Keepout Filter 也覆盖优选通道场景，机器人应仅在预定义通道和允许区域移动（如仓库）。要使用此功能，需准备掩码图像，通道和允许区域标记为自由值，其他区域标记为占用。在 `trinary` 或 `scale` 模式下绘制掩码的提示：通常属于通道的像素远少于覆盖其他区域的像素。此时可 initially 用黑铅笔在白背景上绘制所有通道数据，然后（保存 PGM 前）使用图像编辑器「颜色反转」工具。

为简化，示例中将要用黑色（`trinary` 模式下表示占用地图）填充要标记为禁入区的区域：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_keepout_filter/assets/drawing_keepout_mask.png" alt="drawing_keepout_mask.png" width="800">

所有禁入区填充完成后，保存 `depot_keepout.pgm` 图像。

与其他地图一样，过滤器掩码需要自己的 YAML 元数据文件。复制 [depot.yaml](https://github.com/ros-navigation/navigation2/blob/main/nav2_bringup/maps/depot.yaml) 为 `depot_keepout.yaml`。打开 `depot_keepout.yaml` 并修正 `image` 字段指向新 PGM 掩码：

```
image: depot.pgm
->
image: depot_keepout.pgm

```

由于过滤器掩码图像作为主地图副本创建，YAML 文件其他字段无需更改。保存 `depot_keepout.yaml`，新过滤器掩码即可使用。

> **注意**
>
> 世界地图本身和过滤器掩码可有不同尺寸、原点和分辨率，这在过滤器掩码覆盖地图上较小区域，或一个掩码重复使用多次（如标注酒店相同形状房间的禁入区）时很有用。此情况下还需修正 YAML 中的 `resolution` 和 `origin` 字段，使过滤器掩码正确叠加在原地图上。

> **注意**
>
> 另一重要说明：由于 Costmap2D 不支持朝向，`origin` 向量的第三个「yaw」分量必须为零。例如：`origin: [1.25, -5.18, 0.0]`。

### 2. 配置 Costmap Filter Info Publisher Server {#configure-costmap-filter-info-publisher-server}

每个 costmap 过滤器以 `nav2_msgs/CostmapFilterInfo` 类型消息读取传入元信息（如过滤器类型或数据转换系数）。这些消息由 [Costmap Filter Info Publisher Server](https://github.com/ros-navigation/navigation2/tree/main/nav2_map_server/src/costmap_filter_info) 发布。该服务器作为 lifecycle 节点运行。根据[设计文档](https://github.com/ros-navigation/navigation2/blob/main/doc/design/CostmapFilters_design.pdf)，`nav2_msgs/CostmapFilterInfo` 消息与 `OccupancyGrid` 过滤器掩码话题成对发布。因此，除 Costmap Filter Info Publisher Server 外，还需启用配置为发布过滤器掩码的新 Map Server 实例。

要在配置中启用 Keepout Filter，两个服务器都应在 Python launch 文件中作为 lifecycle 节点启用。也可作为 Composition Nodes 添加到 Navigation Component Container，示例如下：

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
    keepout_mask_yaml_file = LaunchConfiguration('keepout_mask')
    use_sim_time = LaunchConfigAsBool('use_sim_time')
    autostart = LaunchConfigAsBool('autostart')
    params_file = LaunchConfiguration('params_file')
    use_composition = LaunchConfigAsBool('use_composition')
    container_name = LaunchConfiguration('container_name')
    container_name_full = (namespace, '/', container_name)
    use_respawn = LaunchConfigAsBool('use_respawn')
    use_keepout_zones = LaunchConfigAsBool('use_keepout_zones')
    log_level = LaunchConfiguration('log_level')

    lifecycle_nodes = ['keepout_filter_mask_server', 'keepout_costmap_filter_info_server']

    # Map fully qualified names to relative ones so the node's namespace can be prepended.
    remappings = [('/tf', 'tf'), ('/tf_static', 'tf_static')]

    yaml_substitutions = {
        'KEEPOUT_ZONE_ENABLED': use_keepout_zones,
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

    declare_keepout_mask_yaml_cmd = DeclareLaunchArgument(
        'keepout_mask',
        default_value='',
        description='Full path to keepout mask yaml file to load',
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

    declare_use_keepout_zones_cmd = DeclareLaunchArgument(
        'use_keepout_zones', default_value='True',
        description='Whether to enable keepout zones or not'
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
                condition=IfCondition(use_keepout_zones),
                package='nav2_map_server',
                executable='map_server',
                name='keepout_filter_mask_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params, {'yaml_filename': keepout_mask_yaml_file}],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                condition=IfCondition(use_keepout_zones),
                package='nav2_map_server',
                executable='costmap_filter_info_server',
                name='keepout_costmap_filter_info_server',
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
                name='lifecycle_manager_keepout_zone',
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
                condition=IfCondition(use_keepout_zones),
                composable_node_descriptions=[
                    ComposableNode(
                        package='nav2_map_server',
                        plugin='nav2_map_server::MapServer',
                        name='keepout_filter_mask_server',
                        parameters=[
                            configured_params,
                            {'yaml_filename': keepout_mask_yaml_file}
                        ],
                        remappings=remappings,
                    ),
                    ComposableNode(
                        package='nav2_map_server',
                        plugin='nav2_map_server::CostmapFilterInfoServer',
                        name='keepout_costmap_filter_info_server',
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
                        name='lifecycle_manager_keepout_zone',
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
    ld.add_action(declare_keepout_mask_yaml_cmd)
    ld.add_action(declare_use_sim_time_cmd)
    ld.add_action(declare_params_file_cmd)
    ld.add_action(declare_use_composition_cmd)
    ld.add_action(declare_container_name_cmd)
    ld.add_action(declare_use_respawn_cmd)
    ld.add_action(declare_use_keepout_zones_cmd)
    ld.add_action(declare_log_level_cmd)

    # Add the actions to launch all of the map modifier nodes
    ld.add_action(load_nodes)
    ld.add_action(load_composable_nodes)

    return ld

```

其中 `params_file` 变量应设为包含 Costmap Filter Info Publisher Server 和 Map Server 节点 ROS 参数的 YAML 文件。这些参数及其含义见 [Map Server](https://docs.nav2.org/configuration/packages/configuring-map-server.html#configuring-map-server) 页面。`params_file` 示例如下：

```
keepout_filter_mask_server:
  ros__parameters:
    topic_name: "keepout_filter_mask"
    # yaml_filename: ""

keepout_costmap_filter_info_server:
  ros__parameters:
    type: 0
    filter_info_topic: "keepout_costmap_filter_info"
    mask_topic: "keepout_filter_mask"
    base: 0.0
    multiplier: 1.0

```

请注意：

- 对于 Keepout Filter，costmap 过滤器 `type` 应设为 `0`。
- 过滤器掩码话题名在 Costmap Filter Info Publisher Server 的 `mask_topic` 参数与 Map Server 的 `topic_name` 参数中必须相同。
- 根据 Costmap Filters 设计，`OccupancyGrid` 值线性变换为过滤器空间中的 feature map。对于 Keepout Filter，这些值直接作为过滤器空间值传递，无线性转换。虽然 `base` 和 `multiplier` 系数在 Keepout Filter 中未使用，但应分别设为 `0.0` 和 `1.0`，以明确表示 `OccupancyGrid` 值到过滤器值空间的一一对应。

### 3. 启用 Keepout Filter {#enable-keepout-filter}

Costmap Filters 是 Costmap2D 插件。可在 `nav2_params.yaml` 的 `plugins` 参数中添加 `keepout_filter` 以在 Costmap2D 中启用 `KeepoutFilter` 插件。可将其放在 `global_costmap` 中用于带禁入区的规划，放在 `local_costmap` 中确保机器人不会尝试驶入禁入区。KeepoutFilter 插件应定义以下参数：

- `plugin`：插件类型。此处为 `nav2_costmap_2d::KeepoutFilter`。
- `filter_info_topic`：过滤器信息话题名。必须与上一章 Costmap Filter Info Publisher Server 的 `filter_info_topic` 参数相同。

`KeepoutFilter` 支持的完整参数列表见 [Keepout Filter Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/keepout_filter.html#keepout-filter) 页面。

值得注意的是，仅对 `global_costmap` 启用 `KeepoutFilter` 会使路径规划器构建绕过禁入区的路径。仅对 `local_costmap` 启用会使机器人不进入禁入区，但路径仍可能穿过它们。因此最佳实践是在 `nav2_params.yaml` 的 `global_costmap` 和 `local_costmap` 中同时启用 `KeepoutFilter`。但并非总是如此。某些情况下全局和局部 costmap 的禁入区不必相同，例如机器人不允许故意进入禁入区，但若已在其中，可快速进出（如擦边或擦角）。此情况下无需使用局部 costmap 副本的额外资源。

要对全局和局部 costmap 使用相同掩码启用 `KeepoutFilter`，使用以下配置：

```
global_costmap:
  global_costmap:
    ros__parameters:
      ...
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      filters: ["keepout_filter"]
      ...
      keepout_filter:
        plugin: "nav2_costmap_2d::KeepoutFilter"
        enabled: True
        filter_info_topic: "keepout_costmap_filter_info"
...
local_costmap:
  local_costmap:
    ros__parameters:
      ...
      plugins: ["voxel_layer", "inflation_layer"]
      filters: ["keepout_filter"]
      ...
      keepout_filter:
        plugin: "nav2_costmap_2d::KeepoutFilter"
        enabled: True
        filter_info_topic: "keepout_costmap_filter_info"

```

> **注意**
>
> 所有 costmap 过滤器应通过 `filters` 参数启用——虽然技术上可包含在 layered costmap 本身中。这与 layer 插件分离，以防止 layer 间干扰，尤其是 inflation layer。

### 4. 运行 Nav2 栈 {#run-nav2-stack}

Keepout Filter 的即用型独立 Python launch 脚本、ROS 参数 YAML 文件和过滤器掩码示例可在 [nav2_bringup](https://github.com/ros-navigation/navigation2/tree/main/nav2_bringup) 目录中找到。运行演示只需：

```
ros2 launch nav2_bringup tb4_simulation_launch.py

```

并检查过滤器是否如下方图片正常工作：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_keepout_filter/assets/keepout_global.png" alt="keepout_global.png" width="800">

> **注意**
>
> 更多示例和额外上下文，请参阅 Navigation2 教程 [nav2_costmap_filters_demo](https://github.com/ros-navigation/navigation2_tutorials/tree/rolling/nav2_costmap_filters_demo)
