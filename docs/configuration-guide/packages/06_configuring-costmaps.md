# 配置 Costmap 2D（Configuring Costmap 2D）

> 原文：[Configuring Costmap 2D](https://docs.nav2.org/configuration/packages/configuring-costmaps.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_costmap_2d)。

Costmap 2D 包实现了用于环境表示的基于 2D 栅格的成本地图，以及若干传感器处理插件（AI 输出、深度传感器障碍物缓冲、语义信息等）。它在 planner 与 controller server 中用于创建检查碰撞或更高代价区域以绕行所需的空间。

## Costmap2D ROS 参数（Costmap2D ROS Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `always_send_full_costmap` | bool | False | 是否每次更新都发送完整 costmap，而非仅发送增量更新。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |
| `footprint_padding` | double | 0.01 | footprint 的填充量（米）。 |
| `footprint` | vector\<double\> | "[]" | 作为字符串传入的有序 footprint 点集，必须为闭合集合。例如，以下定义边长 0.2 米的正方形基座：`footprint: "[ [0.1, 0.1], [0.1, -0.1], [-0.1, -0.1], [-0.1, 0.1] ]"`。 |
| `global_frame` | string | "map" | 参考坐标系。 |
| `height` | int | 5 | costmap 高度（米）。 |
| `width` | int | 5 | costmap 宽度（米）。 |
| `lethal_cost_threshold` | int | 100 | 占用栅格地图中被视为致命障碍的最小代价。 |
| `map_vis_z` | double | 0.0 | 用于可视化的地图高度，有助于避免 RViz 闪烁问题（例如 -0.008）。 |
| `origin_x` | double | 0.0 | costmap 相对于宽度的 X 原点（米）。 |
| `origin_y` | double | 0.0 | costmap 相对于高度的 Y 原点（米）。 |
| `publish_frequency` | double | 1.0 | costmap 发布到话题的频率（Hz）。较高值提供更频繁的可视化与调试更新，但增加带宽占用。 |
| `resolution` | double | 0.1 | costmap 中每个单元格（像素）的分辨率（米）。较小值提高地图精度与障碍物细节，但需要更多计算。较大值降低计算负载，但可能遗漏细小障碍物。 |
| `robot_base_frame` | string | "base_link" | 机器人基座坐标系。 |
| `robot_radius` | double | 0.1 | 若未提供 footprint 坐标时使用的机器人半径。 |
| `subscribe_to_stamped_footprint` | bool | False | 若为 true，costmap 将订阅 PolygonStamped footprint 消息而非 Polygon 消息。这使 footprint 可包含时间戳与坐标系信息，对需要时间感知 footprint 数据的应用很有用。 |
| `rolling_window` | bool | False | 若为 true，costmap 随机器人移动，保持以机器人为中心的局部视图。通常用于局部 costmap。若为 false，costmap 固定在全局坐标系中。 |
| `track_unknown_space` | bool | False | 若为 false，将未知空间视为自由空间；否则视为未知空间。 |
| `transform_tolerance` | double | 0.3 | TF 变换容差。 |
| `initial_transform_timeout` | double | 60.0 | 等待从机器人基座坐标系到全局坐标系的变换可用的时间。若超时，配置阶段将中止。 |
| `trinary_costmap` | bool | True | 占用栅格地图是否应仅解释为 3 个值（free、occupied、unknown），还是使用其存储的值。 |
| `unknown_cost_value` | int | 255 | 若跟踪未知空间时的未知空间代价。 |
| `inscribed_obstacle_cost_value` | int | 99 | 在 costmap 转换操作中表示 `INSCRIBED_INFLATED_OBSTACLE` 的 OccupancyGrid 值。 |
| `update_frequency` | double | 5.0 | costmap 更新频率。 |
| `use_maximum` | bool | False | 合并多个 costmap 层时是否使用最大代价。若为 true，保留最高代价，确保障碍物不被覆盖。若为 false，较新的层可能覆盖先前的代价值。 |
| `plugins` | vector\<string\> | {"static_layer", "obstacle_layer", "inflation_layer"} | 用于参数命名空间与名称的插件映射名称列表。 |
| `filters` | vector\<string\> | {} | 用于参数命名空间与名称的 costmap filter 映射名称列表。 |

> **注意**
>
> 若设置了 `footprint` 参数，`isPathValid` 将执行完整碰撞检测。若设置了 `robot_radius`，`isPathValid` 将执行圆形碰撞检测。
>
> 注意 footprint 也可通过 costmap 的 `~/footprint` 话题随时间调整，以便根据机器人状态变化（例如附加机械臂运动、拾取托盘或其他改变机器人形状的动作）更新多边形。

> **注意**
>
> 此列表中定义的每个插件命名空间都需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的插件类型。

`plugins` 示例：

```
local_costmap:
  ros__parameters:
    plugins: ["obstacle_layer", "voxel_layer", "inflation_layer"]
    obstacle_layer:
      plugin: "nav2_costmap_2d::ObstacleLayer"
    voxel_layer:
      plugin: "nav2_costmap_2d::VoxelLayer"
    inflation_layer:
      plugin: "nav2_costmap_2d::InflationLayer"

```

> **注意**
>
> Costmap filter 也是可加载的插件，与普通 costmap 层相同。此分离是为了避免插件与 filter 相互干扰，并将这些 filter 置于合并后的分层 costmap 之上。与插件一样，此列表中定义的每个 costmap filter 命名空间都需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的 filter 插件类型。

`filters` 示例：

```
local_costmap:
  ros__parameters:
    filters: ["keepout_filter", "speed_filter"]
    keepout_filter:
      plugin: "nav2_costmap_2d::KeepoutFilter"
    speed_filter:
      plugin: "nav2_costmap_2d::SpeedFilter"

```

## 默认插件（Default Plugins）

当未覆盖 `plugins` 参数时，将加载以下默认插件：

| 命名空间 | 插件 |
| --- | --- |
| "static_layer" | "nav2_costmap_2d::StaticLayer" |
| "obstacle_layer" | "nav2_costmap_2d::ObstacleLayer" |
| "inflation_layer" | "nav2_costmap_2d::InflationLayer" |

## 插件参数（Plugin Parameters）

- [Static Layer Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/static.html)
- [Inflation Layer Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/inflation.html)
- [Legacy Inflation Layer Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/inflation_legacy.html)
- [Asymmetric Inflation Layer Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/asymmetric_inflation.html)
- [Obstacle Layer Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/obstacle.html)
- [Voxel Layer Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/voxel.html)
- [Range Sensor Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/range.html)
- [Denoise Layer Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/denoise.html)
- [Plugin Container Layer Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/plugin_container.html)

## Costmap Filter 参数（Costmap Filters Parameters）

- [Keepout Filter Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/keepout_filter.html)
- [Speed Filter Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/speed_filter.html)
- [Binary Filter Parameters](https://docs.nav2.org/configuration/packages/costmap-plugins/binary_filter.html)

## 示例（Example）

```
global_costmap:
  global_costmap:
    ros__parameters:
      footprint_padding: 0.03
      update_frequency: 1.0
      publish_frequency: 1.0
      transform_tolerance: 0.1
      global_frame: map
      robot_base_frame: base_link
      robot_radius: 0.22 # radius set and used, so no footprint points
      resolution: 0.05
      plugins: ["static_layer", "obstacle_layer", "voxel_layer", "inflation_layer"]
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        enabled: True
        observation_sources: scan
        footprint_clearing_enabled: true
        max_obstacle_height: 2.0
        combination_method: 1
        scan:
          topic: /scan
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          max_obstacle_height: 2.0
          min_obstacle_height: 0.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          inf_is_valid: false
      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        enabled: True
        footprint_clearing_enabled: true
        max_obstacle_height: 2.0
        publish_voxel_map: True
        origin_z: 0.0
        z_resolution: 0.05
        z_voxels: 16
        unknown_threshold: 15
        mark_threshold: 0
        observation_sources: pointcloud
        combination_method: 1
        pointcloud:  # no frame set, uses frame from message
          topic: /intel_realsense_r200_depth/points
          max_obstacle_height: 2.0
          min_obstacle_height: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          clearing: True
          marking: True
          data_type: "PointCloud2"
          transport_type: "raw"  # raw or/ with compression (zlib, draco, zstd)
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: True
        enabled: true
        subscribe_to_updates: true
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        enabled: true
        inflation_radius: 0.55
        cost_scaling_factor: 1.0
        inflate_unknown: false
        inflate_around_unknown: true
      always_send_full_costmap: True
      introspection_mode: "disabled"

local_costmap:
  local_costmap:
    ros__parameters:
      update_frequency: 5.0
      publish_frequency: 2.0
      global_frame: odom
      robot_base_frame: base_link
      rolling_window: true
      width: 3
      height: 3
      resolution: 0.05
      introspection_mode: "disabled"

```

---

返回 [Configuration Guide](../index.md)
