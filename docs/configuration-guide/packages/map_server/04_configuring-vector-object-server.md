# 配置 Vector Object Server（Configuring Vector Object Server）

> 原文：[Configuring Vector Object Server](https://docs.nav2.org/configuration/packages/map_server/configuring-vector-object-server.html)  
> 所属：[Configuration Guide](../../index.md)

Vector Object Server 实现了将矢量对象（如多边形和圆）放置到 OccupancyGrid 栅格地图上的服务器。输出栅格地图由 Vector Object Server 发布，可在 Nav2 栈内或栈外任意位置使用。

Vector Object Server 的主要应用是将多边形对象或区域的栅格地图与现有环境 costmap 结合输出，用于机器人导航（例如动态障碍物仿真/高亮、传感器噪声去除、地图上的 blackout 区域、合成测试等）。矢量对象在启动时一次性栅格化，而非每轮迭代或运行时栅格化，然后提供给 costmap 层或其他消费者，以提升性能。典型设置模型是启用 Costmap Filters 的 Nav2 栈，与 Vector Object Server 协同运行，后者生成作为 Costmap Filters 输入 mask 的矢量化 OccupancyGrid 地图：

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/map_server/vector_object_server/assets/vo_design.png" alt="vo_design.png" width="800">

</p>

这些矢量形状可通过 ROS 输入参数添加，也可通过以下服务调用处理：`AddShapes.srv` 用于添加新形状或修改现有形状；`RemoveShapes.srv` 用于从地图移除任意或全部形状；`GetShapes.srv` 用于返回地图上的所有形状。

每个矢量形状由其 `unique_identifier_msgs/UUID` 标识。开发者可选择手动指定新形状的 UUID，或由 Vector Object Server 自动生成。始终可通过调用 `GetShapes.srv` 获取响应，其中包含所有形状的 UUID 及其属性。

Vector Object Server 将形状放置到地图上。每个矢量对象在 `{-1}, [0..100]` 范围内有各自数值，与 OccupancyGrid 数值对应。矢量对象可相互重叠，使用以下全局重叠规则之一：(a) 按矢量对象到达服务器的相同顺序顺序重叠；(b) 从所有矢量对象与地图背景（若已知）中取最大/最小值。

本页描述 Vector Object Server 的全部配置参数。有关如何使用自有 Vector Object Server 进行导航的更多信息，请参阅 [使用 Vector Objects 导航](../../../general-tutorials/docs/26_navigation2_with_vector_objects.md) 教程。

## 特性（Features）

- 当前支持以下矢量形状放置到地图上：
  - 多边形
  - 圆
- 多边形可用任意值填充，或绘制为多边形链（若非闭合形状）：

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/map_server/vector_object_server/assets/polygon_closed.png" alt="polygon_closed.png" width="800">

</p>

- 圆可用任意值填充，或不填充（仅将圆边界放置到地图上）：

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/map_server/vector_object_server/assets/circle_fill.png" alt="circle_fill.png" width="800">

</p>

- 矢量形状可在 Vector Object Server 启动时通过 ROS 参数一次性设置，并可通过以下服务调用随时间添加/修改/移除：
  - `AddShapes.srv`：添加新形状或修改现有形状
  - `RemoveShapes.srv`：从地图移除任意或全部形状
  - `GetShapes.srv`：获取所有形状及其属性
- 矢量形状由其 UUID（`unique_identifier_msgs/UUID`）标识，新形状自动生成，或由开发者手动指定。
- 矢量形状可放置于任意坐标系：
  - 若至少一个形状设置在与地图不同的坐标系中，将启用动态更新模型：该形状可随时间移动，输出地图将按给定频率动态发布。
  - 若所有形状均设置在与地图相同的坐标系中，地图仅在 Vector Object Server 启动时以及每次调用 `AddShapes.srv` 或 `RemoveShapes.srv` 修改形状时发布/更新一次。

## 覆盖用例（Covered use-cases）

Vector Object Server 发布输出地图作为 [Costmap Filters](https://docs.nav2.org/migration/Foxy.html#costmap-filters) 的输入 mask，使用多边形矢量区域表示而非栅格 mask，可实现以下示例用例：

- 禁入区域
- 限速区域
- costmap 上的虚拟障碍物
- 地理围栏 / 外边界与内部虚拟障碍物
- 机器人 footprint（或任意其他移动对象）替换
- 隐藏 costmap 中的部分区域
- 传感器噪声去除
- 动态对象仿真/高亮
- 其他测试用途

## 参数（Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `map_topic` | string | "vo_map" | 输出话题，发布带有矢量对象的 OccupancyGrid 地图。 |
| `global_frame_id` | string | "map" | 发布地图的坐标系名称。 |
| `enforce_global_frame_id` | bool | false | 强制所有形状使用全局坐标系 ID。任何具有非空且不同于全局坐标系 ID 的 frame ID 的形状将导致失败。这也会禁用 TF listener 的创建。 |
| `resolution` | double | 0.05 | 输出地图分辨率（米）。 |
| `default_value` | int | -1 (unknown) | 用于填充输出地图背景的默认 OccupancyGrid 值。 |
| `overlay_type` | int | 0 | 一个矢量对象与其他对象及地图的重叠方式。支持以下值：<br>- 0（`OVERLAY_SEQ`）：按到达顺序叠加矢量对象。<br>- 1（`OVERLAY_MAX`）：从矢量对象与地图中取最大值。<br>- 2（`OVERLAY_MIN`）：从矢量对象与地图中取最小值。在可能时，未知 OccupancyGrid 值始终被覆盖。 |
| `update_frequency` | double | 1.0 | 输出地图更新频率（启用动态更新模型时）。 |
| `transform_tolerance` | double | 0.1 | 当任意形状放置在与地图不同的坐标系中时的变换容差。 |
| `shapes` | vector\<string\> | {} | 矢量对象（多边形和圆）列表。默认为空。 |

### 形状参数（Shapes parameters）

`<shape_name>` 为该矢量对象对应的形状名称字符串。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `<shape_name>.type` | string | N/A | 矢量对象形状类型。可用值为 `polygon` 和 `circle`。未指定将导致错误。 |
| `<shape_name>.uuid` | string | N/A | 形状 UUID，格式为 `12345678-9abc-def0-1234-56789abcdef0`。可选，若未指定，Vector Object Server 将自动生成。 |
| `<shape_name>.frame_id` | string | "" | 给定形状的 frame ID。空值视为地图的全局坐标系。 |
| `<shape_name>.value` | int | 100 (occupied) | 放置到地图上的形状值。 |

#### 仅适用于多边形的参数（Parameters applicable for polygons only）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `<shape_name>.points` | vector\<double\> | N/A | 多边形顶点，格式为 `[p1.x, p1.y, p2.x, p2.y, p3.x, p3.y, ...]`（例如正方形为 `[0.5, 0.5, 0.5, -0.5, -0.5, -0.5, -0.5, 0.5]`）。三角形至少 3 个点。若未正确指定（少于 6 个或向量项数为奇数）或未指定，将导致错误。 |
| `<shape_name>.closed` | bool | true | 多边形是否闭合（并填充），否则绘制为多边形链。 |

#### 仅适用于圆的参数（Parameters applicable for circles only）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `<shape_name>.center` | vector\<double\> | N/A | 圆心，格式为 `{center.x, center.y}`（例如 `{0.2, 0.3}`）。必须恰好包含 2 项：给定坐标系中圆心的 X 和 Y 坐标，否则将导致错误。 |
| `<shape_name>.radius` | double | N/A | 圆半径。若小于零或未指定，将导致错误。 |
| `<shape_name>.fill` | bool | true | 圆是否用给定值填充，否则仅绘制圆边界。 |

## 示例（Example）

以下是 Vector Object Server 的配置 YAML 示例：

```
vector_object_server:
  ros__parameters:
    map_topic: "vo_map"
    global_frame_id: "map"
    enforce_global_frame_id: False
    resolution: 0.05
    default_value: -1
    overlay_type: 0
    update_frequency: 1.0
    transform_tolerance: 0.1
    shapes: ["Poly", "CircleA", "CircleB"]
    Poly:
      type: "polygon"
      frame_id: "map"
      closed: True
      value: 100
      points: [0.3, 0.3, 0.3, -0.3, 0.0, -0.3, 0.0, 0.3]
    CircleA:
      type: "circle"
      frame_id: "map"
      fill: True
      value: 10
      center: [3.0, 3.0]
      radius: 0.5
      uuid: "7b3f3d7d-135c-4b6c-aca1-7a84d1050505"
    CircleB:
      type: "circle"
      frame_id: "map"
      fill: False
      value: 90
      center: [3.5, 3.5]
      radius: 1.5

```

对此配置，Vector Object Server 将生成以下地图：

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/map_server/vector_object_server/assets/vo_config_map.png" alt="vo_config_map.png" width="800">

</p>

---

返回 [Configuration Guide](../../index.md)
