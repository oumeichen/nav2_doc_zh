# 配置 Route Server（Configuring Route Server）

> 原文：[Configuring Route Server](https://docs.nav2.org/configuration/packages/configuring-route-server.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_route)。

`nav2_route` 中的 Route Server 实现了通过预定义导航图计算路径的服务器，而非像 Planner Server 那样使用自由空间规划。它可用于在紧密跟随特定路线时完全替代自由空间规划，或通过长距离路由增强全局 planner。此时，planner 仅针对路线未来必要部分，利用局部环境信息生成可行路径。

图本身关联的规则很少，但可通过 AI、几何或概率技术手动或自动生成。结构化环境应用可参考 [Route Graph Generation](../../general-tutorials/docs/route_server_tools/03_route_graph_generation.md) 与 [Route Graph Generation LIF Editor](../../general-tutorials/docs/route_server_tools/02_route_graph_generation_lif_editor.md) 教程，了解如何使用 QGIS、Rviz2 和/或 LIF 生成图。对于结构化程度较低的环境，也可使用采样或程序化生成技术创建图，例如使用 [NVIDIA 的 SWAGGER 项目](https://github.com/nvidia-isaac/SWAGGER)，它可从地图图像生成图，并提供转换为 geojson 的工具以便与 Nav2 Route 集成。另有 [SWAGGER Route Graph Generation](../../general-tutorials/docs/route_server_tools/04_swagger_generation.md) 教程协助该流程。

还有若干可通过插件自定义的位置：

* Edge Scorer：基于任意用户定义的语义信息与所选优化准则，为边启用自定义评分函数。
* Route Operation：在进入或离开路线边或到达节点时执行用户定义动作，包括使用节点与边语义信息。
* Route Graph Parser：使用所选格式（如 geoJSON、OpenStreetMap 等）解析图文件，并转换为内部图表示。

有关性能指标、设计、建议与图格式等更多信息，见该包的 README 文件。

## 服务器参数（Server Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `base_frame` | string | "base_link" | 未使用 `use_start` 请求参数时，用于获取机器人位姿的机器人基座坐标系。 |
| `route_frame` | string | "map" | 在其内规划的路线图坐标系。若图文件中的值不是相对于该坐标系，将自动变换。 |
| `path_density` | double | 0.05 | 若使用 `nav_msgs/Path` 路线而非节点与边集合，输出路线中路径点的密度。用于上采样路线为可跟随的路径。 |
| `max_iterations` | int | 0 | 最大规划迭代次数。若为 0，则使用最大可能迭代次数。 |
| `max_planning_time` | double | 2.0 | 最大规划时间。 |
| `smooth_corners` | bool | false | 找到路线后，是否平滑后续边形成的拐角。 |
| `smoothing_radius` | double | 1.0 | 若启用拐角平滑，拟合到边形成拐角的半径。 |
| `smoothing_angle_threshold` | double | 2.9 | 角度阈值（rad）。若角度 > 阈值，则不应用平滑。这可避免因小差异或标注误差导致对基本直线段的不必要平滑。2.9 rad 为 166 deg，意味着对于彼此在 14 deg 以内接近反平行的段不会平滑。 |
| `costmap_topic` | string | 'global_costmap/costmap_raw' | 服务器级 costmap 订阅者使用的 costmap。创建此订阅以辅助 goal intent extractor（若启用基于 BFS 的终端路线节点查找），并在设置为相同话题时与 Collision Monitor Operation 和 Costmap Edge Scorer 共享。否则，这些插件将创建各自 costmap 话题的订阅者。 |
| `tracker_update_rate` | double | 50.0 | tracker 更新频率（使用 `ComputeAndTrackRoute` action 时），用于检查路径跟踪状态并执行 route operations。 |
| `aggregate_blocked_ids` | bool | false | 是否在导航请求生命周期内聚合 route operations 报告的 blocked ID，或仅使用当前标记的 blocked ID。 |
| `boundary_radius_to_achieve_node` | double | 1.0 | 使用 `ComputeAndTrackRoute` 时，边界条件（起点、终点）处标记节点已到达的半径。注意这与 goal tolerance 不同，route 或 path follower（controller）将继续运行直到满足其 goal tolerance。 |
| `radius_to_achieve_node` | double | 1.0 | 使用 `ComputeAndTrackRoute` 时，非边界条件下进入容差范围内标记节点已到达的半径。注意这是认为可达的半径，但会进行 refine 过程以更准确识别节点到达时刻。该半径是触发此过程的阈值。请根据路径跟踪容差设置得足够宽松。 |
| `max_prune_dist_from_edge` | double | 8.0 | 考虑将边 prune 为进行中时的最大离边距离（即若离边太远，prune 它没有意义）。 |
| `min_prune_dist_from_goal` | double | 0.15 | 使用 `use_poses` 时，距请求 goal pose 的最小离 goal node 距离，用于考虑 prune 为已通过，以防 goal pose 非常接近 goal node 但不精确。 |
| `min_prune_dist_from_start` | double | 0.1 | 使用 `use_poses` 时，距 start pose 的最小离 start node 距离，用于考虑 prune 为已通过，以防 start pose 非常接近 start node 但不精确。进行主要在图上的导航以从机器人附近的 start node 连接到路线而不 prune 时，设为约 goal tolerance 的 3–5 倍可能是好选择。 |
| `prune_goal` | bool | true | 是否因 goal node 在空间上已过请求的 goal pose（仅 pose 请求 `use_poses`）而从路线 prune goal node。 |
| `enable_nn_search` | bool | true | 使用 pose 请求时，是否使用广度优先搜索查找最近可遍历节点（true），或仅查找最近节点（false）作为起点和终点。 |
| `max_nn_search_iterations` | int | 10000 | 执行广度优先搜索以查找最近可遍历起点和 goal 节点的最大迭代次数。 |
| `num_nearest_nodes` | int | 5 | 从 Kd-tree 提取的最近邻数量，用于在广度优先搜索中检查。 |
| `graph_filepath` | string | "" | 加载的图文件路径。初始化时可为空，但之后必须通过服务器的 set graph 服务设置图。 |
| `graph_file_loader` | string | "GeoJsonGraphFileLoader" | 要使用的图文件加载器插件名称。 |
| `graph_file_loader.plugin` | string | "nav2_route::GeoJsonGraphFileLoader" | 要使用的图加载插件。默认使用 `geojson`。 |
| `edge_cost_functions` | vector\<string\> | ["DistanceScorer", "DynamicEdgesScorer"] | 用于规划目的对边评分的 edge cost functions。默认优化最短距离，同时提供服务 cost function 以设置任意 cost 或通过服务标记边为关闭。 |
| `operations` | vector\<string\> | ["AdjustSpeedLimit", "ReroutingService"] | 用于 `ComputeAndTrackRoute` 的 route operation 插件。默认有 speed limit 调节器与 ROS 服务请求 rerouting operation。 |
| `<name>.plugin` | string | "" | 在该名称下加载的插件。`edge_cost_functions.<name>` 命名空间也是定义插件特定参数的位置。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

## Edge Scorer 参数（Edge Scorer Parameters）

### CostmapScorer

该 edge scoring 插件基于边上的 costmap cost 进行评分。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `weight` | double | 1.0 | 相对边评分权重。 |
| `costmap_topic` | string | global_costmap/costmap_raw | 用于评分的 costmap 话题。 |
| `max_cost` | double | 253.0 | 认为路线被阻塞的最大 cost（253.0）。 |
| `use_maximum` | bool | true | 是否基于单一最大值或平均值评分。 |
| `invalid_on_collision` | bool | true | 是否将碰撞状态视为终止条件。 |
| `invalid_off_map` | bool | true | 是否将路线离开地图视为无效。 |
| `check_resolution` | int | 1 | 检查 cost 的分辨率（1 = costmap 分辨率，2 = 2 倍 costmap 分辨率，依此类推）。 |

### DistanceScorer

该 edge scoring 插件基于边长度评分。若提供 `speed_tag`，则用于按遍历时间缩放。必须是百分比；若使用绝对速度限制，见下方 `TimeScorer` 插件。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `weight` | double | 1.0 | 相对边评分权重。 |
| `speed_tag` | string | "speed_limit" | 查找百分比速度限制（speed_limit）的图元数据键。 |

### TimeScorer

该 edge scoring 插件基于遍历边长度所需时间评分。将使用边距离，按机器人过边的绝对速度限制比例加权。若图中未设置，则使用参数化最大速度。若边的元数据中有先前遍历的实际测量时间，将使用该值。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `weight` | double | 1.0 | 相对边评分权重。 |
| `speed_tag` | string | "abs_speed_limit" | 查找绝对速度限制的图元数据键。 |
| `time_tag` | string | "abs_time_taken" | 查找绝对遍历时间的图元数据键。 |
| `max_vel` | double | 0.5 | 若未设置速度限制或已用时间，使用的最大速度。 |

### PenaltyScorer

该 edge scoring 插件基于图文件中为特定边静态设置的 penalty 评分。可基于应用已知逻辑对空间中导航策略偏好加权。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `weight` | double | 1.0 | 相对边评分权重。 |
| `penalty_tag` | string | "penalty" | 查找 penalty 值的图元数据键。 |

### SemanticScorer

该 edge scoring 插件基于图文件中提供的语义信息评分。可通过参数化键的值检查边的语义类，或搜索所有键名以匹配已知语义类并应用权重（例如 class: highway 或 highway: \<some other application info\>）。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `weight` | double | 1.0 | 相对边评分权重。 |
| `semantic_classes` | vector\<string\> | [] | 希望基于其评分的图中语义类列表。 |
| `<for each class>` | double | N/A | 分配给该语义类的 cost。例如：`highway: 8.4`。 |
| `semantic_key` | string | class | 在边元数据中搜索边语义数据的键。若为空字符串，则改为查看键名。 |

### StartPoseOrientationScorer

该 edge scoring 插件基于从 start node 出发的边（start->goal 向量）与起始 pose 方向的角接近程度评分。将评分加权角距离，或拒绝对超出设定阈值的遍历，以强制路线沿特定方向（即机器人已面向的方向）。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `orientation_weight` | double | 1.0 | 相对边评分权重。 |
| `use_orientation_threshold` | bool | false | 是否使用方向阈值进行遍历的二值有效性判断，或使用加权角距离评分。 |
| `orientation_tolerance` | double | PI/2 | 当 `use_orientation_threshold: true` 时，若边角度相对起始 pose 大于此阈值则拒绝。 |

### GoalPoseOrientationScorer

该 edge scoring 插件基于以 goal node 为终点的边（start->goal 向量）与 goal pose 方向的角接近程度评分。将评分加权角距离，或拒绝对超出设定阈值的遍历，以强制路线沿特定方向（即机器人希望面向的方向）。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `orientation_weight` | double | 1.0 | 相对边评分权重。 |
| `use_orientation_threshold` | bool | false | 是否使用方向阈值进行遍历的二值有效性判断，或使用加权角距离评分。 |
| `orientation_tolerance` | double | PI/2 | 当 `use_orientation_threshold: true` 时，若边角度相对 goal pose 大于此阈值则拒绝。 |

### DynamicEdgesScorer

该 edge scoring 插件基于第三方应用通过服务接口请求的值评分。可动态为任意边设置任意 cost，也可用于关闭和重新打开特定边（若被阻塞、被其他机器人占用而锁定共享使用、因与其他平台重叠而 cost 更高、因 fleet manager 分析该空间吞吐量不足而 cost 增加，或暂时不可遍历）。例如，若其他机器人报告某边被阻塞，所有机器人可避开该边/通道等。

该插件无参数。

## Route Operations 参数（Route Operations Parameters）

### AdjustSpeedLimit

该 route operation 在每次状态变化（例如经过节点）时检查图，若新进入的边包含速度限制，则发布到 speed limit 话题供 controller server 接收。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `speed_limit_topic` | string | speed_limit | 发布新 speed limit 的话题。 |
| `speed_tag` | string | speed_limit | 在图语义元数据中查找 speed limit 的键。 |

### CollisionMonitor

该 route operation 评估路线未来部分相对 costmap 碰撞的有效性。若被阻塞，将根据 `reroute_on_collision` 将边标记为 blocked 以 reroute 绕过阻塞边，或在检测到未来碰撞时使 action 失败。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `costmap_topic` | string | "global_costmap/costmap_raw" | 用于碰撞检测的 costmap 话题。可为局部或全局 costmap，取决于期望的碰撞检测视野。若与服务器 costmap 话题相同，则在此共享而无需重复订阅。 |
| `rate` | double | 1.0 | 碰撞检测频率，而非 tracker 更新频率，因为此操作开销较大。 |
| `max_cost` | double | 253.0 | 达到或超过此 cost 视为无效。 |
| `max_collision_dist` | double | 5.0 | 在路线上机器人位置前方碰撞检测的距离（米）。 |
| `check_resolution` | int | 1 | 检查分辨率，以 costmap 分辨率的倍数计（1 = 1 个 cell，2 = 每 2 个 cell，依此类推）。这降低长距离路线的计算复杂度。 |
| `reroute_on_collision` | bool | true | 碰撞时是否 reroute，或在检测到未来碰撞时以失败退出跟踪任务。 |

### TimeMarker

该 route operation 跟踪遍历特定边所需时间，写入边中以供后续 edge scoring 中改进导航时间估计。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `time_tag` | string | abs_time_taken | 在边内写入所花时间的元数据标签。与 `TimeScorer` 配合使用，提供改进的经验性遍历时间估计。 |

### ReroutingService

该 route operation 接收来自第三方应用的 service 请求以触发 rerouting 请求。

### TriggerEvent

该 route operation 当图节点或边包含此名称的 route operation 时触发外部服务。它使用 std_srvs/Trigger 接口，是 RouteOperationClient\<SrvT\> 基类的演示，可用于按所需触发其他类型、其他名称的事件（开门、呼叫电梯等）。

## 示例（Example）

```
route_server:
  ros__parameters:

    base_frame: "base_link"                       # Robot's base frame
    route_frame: "map"                            # Global reference frame
    path_density: 0.05                            # Density of points for generating the dense nav_msgs/Path from route (m)
    max_iterations: 0                             # Maximum number of search iterations, if 0, uses maximum possible
    max_planning_time: 2.0                        # Maximum planning time (seconds)
    smoothing_corners: true                       # Whether to smooth corners formed by adjacent edges or not
    smoothing_radius: 1.0                         # Radius of corner to fit into the corner

    graph_file_loader: "GeoJsonGraphFileLoader"   # Name of default file loader
      plugin: nav2_route::GeoJsonGraphFileLoader  # file loader plugin to use
    graph_filepath: ""                            # file path to graph to use

    edge_cost_functions: ["DistanceScorer", "DynamicEdgesScorer"]  # Edge scoring cost functions to use
    DistanceScorer:
      plugin: "nav2_route::DistanceScorer"
    DynamicEdgesScorer:
      plugin: "nav2_route::DynamicEdgesScorer"

    operations: ["AdjustSpeedLimit", "ReroutingService"] # Route operations plugins to use
    AdjustSpeedLimit:
      plugin: "nav2_route::AdjustSpeedLimit"
    ReroutingService:
      plugin: "nav2_route::ReroutingService"

    tracker_update_rate: 50.0                     # Rate at which to check the status of path tracking
    aggregate_blocked_ids: false                  # Whether to aggregate the blocked IDs reported by route operations over the lifespan of the navigation request or only use the currently blocked IDs.
    boundary_radius_to_achieve_node: 1.0          # Radius (m) near boundary nodes (e.g. start/end) to enable evaluation of achievement metric
    radius_to_achieve_node: 2.0                   # Radius (m) near route nodes as preliminary condition for evaluation of achievement metric

    max_prune_dist_from_edge: 8.0                       # Max distance from an edge to consider pruning it as in-progress (e.g. if we're too far away from the edge, its nonsensical to prune it)
    min_prune_dist_from_goal: 0.15                      # Min distance from goal node away from goal pose to consider goal node pruning as considering it as being passed (in case goal pose is very close to a goal node, but not exact)
    min_prune_dist_from_start: 0.10                     # Min distance from start node away from start pose to consider start node pruning as considering it as being passed (in case start pose is very close to a start node, but not exact)
    prune_goal: true                              # Whether pruning the goal nodes from the route due to being past the goal pose requested is possible (pose requests only)

```

## 配置 Nav2 Route Server Demo（Configuring the Nav2 Route Server Demo）

Nav2 Route Server demo 是使用 Nav2 Route Server 在 depot 或 warehouse 环境中导航 Turtlebot4 机器人的仿真。[route_example_launch.py](https://github.com/ros-navigation/navigation2/blob/main/nav2_simple_commander/launch/route_example_launch.py) 文件用于启动 demo，可通过以下参数就地配置：

- `MAP_TYPE`：
  - 设为 `depot` 或 `warehouse` 以选择环境。
- `MAP_POSES_DICT`：
  - 包含 depot 与 warehouse 环境中机器人在 Gazebo 中的 spawn pose 的字典。
- `ROUTE_POSES_DICT`：
  - 包含 depot 与 warehouse 环境中机器人起点与 goal pose 的字典。

depot 与 warehouse 环境的所有图文件位于 `nav2_bringup` 包的 [graphs](https://github.com/ros-navigation/navigation2/tree/main/nav2_bringup/graphs) 目录。以下是 depot 与 warehouse 环境路线图的当前可视化：

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/route_server/assets/depot_graph.png" alt="depot_graph.png" width="800">

</p>

depot 环境双向路线图的 RViz 可视化。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/route_server/assets/warehouse_graph.png" alt="warehouse_graph.png" width="800">

</p>

warehouse 环境路线图的 RViz 可视化。除标注节点外，所有节点均为双向。

---

返回 [Configuration Guide](../index.md)
