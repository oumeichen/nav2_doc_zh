# Coverage Server（覆盖规划服务器）

> 原文：[Coverage Server](https://docs.nav2.org/configuration/packages/configuring-coverage-server.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/open-navigation/opennav_coverage)。

`opennav_coverage` 中的 Coverage Server 实现了处理给定田地或区域（笛卡尔坐标或 GPS 坐标）全覆盖规划请求的服务器，使用 Fields2Cover 库。它也可使用 `opennav_row_coverage` 服务器，基于预计算的行集计算覆盖路线和计划。

该项目位于 `opennav_coverage` 中，不在 Nav2 核心内，但计划在 Fields2Cover 提供若干关键功能后进行更长期集成。若希望参与该工作，请联系维护者！

**注意：** 所有带 `default_` 前缀的参数可在 action 请求字段中覆盖。当 Action goal 中未设置模式时，将使用默认值。

## 参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `coordinates_in_cartesian_frame` | bool | true | 进入服务器的请求是否使用笛卡尔坐标（如米）或 GPS 坐标。若为 GPS，将自动转换为 UTM 坐标系（以米为单位）计算覆盖路径，再转换回 GPS 返回给客户端。 |
| `robot_width` | double | 2.1 | 机器人宽度（米）。 |
| `operation_width` | double | 2.5 | 机器人作业宽度（清洁、种植等），用于计算覆盖条带间距。 |
| `min_turning_radius` | double | 0.4 | 连接路线条带时计算路径所用的最小转弯半径（m）。 |
| `linear_curv_change` | double | 2.0 | 连接路线条带时计算路径所用的最大线性曲率变化（1/m²）。 |
| `default_allow_overlap` | bool | false | 默认是否允许覆盖计划中最后一行重叠，以覆盖远边缘区域。仅用于 `opennav_coverage`。 |
| `default_headland_type` | string | `"CONSTANT"` | 默认地头（headland）生成方法。目前仅 `CONSTANT` 有效。仅用于 `opennav_coverage`。 |
| `default_headland_width` | double | 2.0 | 默认地头宽度，从田地或区域中移除后再进行覆盖规划。仅用于 `opennav_coverage`。 |
| `default_swath_type` | string | `"LENGTH"` | 使用 `BRUTE_FORCE` 条带角度类型时，对不同角度条带生成候选进行评分的目标。`opennav_coverage` 选项：`LENGTH`、`COVERAGE`、`NUMBER`；`opennav_row_coverage` 选项：`OFFSET`、`CENTER`、`ROWSARESWATHS`。注意 `Coverage` 比其他选项慢约 10 倍。 |
| `default_swath_angle_type` | double | 1.7e-2 | 生成条带的模式。若未给定，需通过条带生成器目标找到最优角度。选项：`BRUTE_FORCE`、`SET_ANGLE`。仅用于 `opennav_coverage`。 |
| `default_step_angle` | double | 1.7e-2 | 使用 `BRUTE_FORCE` 条带角度类型时，尝试找到路线目标最优角度的角步长。默认 1 度（弧度单位）。仅用于 `opennav_coverage`。 |
| `default_swath_angle` | double | N/A | 使用 `SET_ANGLE` 条带角度类型时，路线目标的最优角度。默认 1 度（弧度单位）。仅用于 `opennav_coverage`。 |
| `default_route_type` | string | `"BOUSTROPHEDON"` | 计算路线时对条带排序的默认顺序。选项：`BOUSTROPHEDON`、`SNAKE`、`SPIRAL`、`CUSTOM`。 |
| `default_custom_order` | vector\<int\> | N/A | `CUSTOM` 模式下路线规划器的默认自定义条带顺序。该自定义顺序长度必须 `>= swaths.size()`。仅在使用 `CUSTOM` 路线类型时相关。 |
| `default_spiral_n` | int | 4 | 创建螺旋路线模式时跳过并折返的默认条带数。仅在使用 `SPIRAL` 路线类型时相关。`SNAKE` 是 Spiral N = 2 的特殊情况。 |
| `default_path_continuity_type` | string | `"CONTINUOUS"` | 计算连接路线的路径时的默认连续性类型。选项：`DISCONTINUOUS`、`CONTINUOUS`。 |
| `default_path_type` | string | `"DUBIN"` | 使用曲线连接路线时的默认路径类型。选项：`DUBIN`、`REEDS_SHEPP`。 |
| `default_turn_point_distance` | double | 0.1 | 在路径和路线中返回点的间距（如 0.1m）。影响输出转弯路径密度及整体导航路径。 |
| `default_offset` | double | 0.0 | 从标注行计算条带时使用的偏移。仅用于 `opennav_row_coverage`。 |
| `order_ids` | bool | 0.0 | 对于 `opennav_row_coverage`，是否按 `id` 顺序重新排列解析的行。 |

## 示例

```
coverage_server:
  ros__parameters:
    coordinates_in_cartesian_frame: true
    robot_width: 2.1
    operation_width: 2.5
    min_turning_radius: 0.4
    linear_curv_change: 2.0
    default_allow_overlap: true
    default_headland_width: 0.5
    default_path_continuity_type: "CONTINUOUS"
    default_path_type: "DUBINS"
    default_route_type: "BOUSTROPHEDON"
    default_swath_angle_type: "BRUTE_FORCE"
    default_swath_type: "LENGTH"
    default_turn_point_distance: 0.1

```
