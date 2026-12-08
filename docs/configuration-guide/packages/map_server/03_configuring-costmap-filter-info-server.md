# 配置 Costmap Filter Info Server（Configuring Costmap Filter Info Server）

> 原文：[Configuring Costmap Filter Info Server](https://docs.nav2.org/configuration/packages/map_server/configuring-costmap-filter-info-server.html)  
> 所属：[Configuration Guide](../../index.md)

Costmap Filter Info Server 负责提供导航栈中使用的 [Costmap Filters](https://docs.nav2.org/migration/Foxy.html#costmap-filters) 相关信息。它在配置的话题上发布 costmap filter mask 的特定元数据，系统中其他组件使用该元数据解释 costmap filter mask 中的数值。

## Costmap Filter Info Server 参数（Costmap Filter Info Server Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `type` | int | 0 | 使用的 costmap filter 类型。这是 filter 解释方式的枚举。预定义类型如下：<br>- 0：keepout 区域 / preferred lanes filter<br>- 1：speed filter，速度限制以最大速度的百分比指定<br>- 2：speed filter，速度限制以绝对值（m/s）指定<br>- 3：binary filter |
| `filter_info_topic` | string | "costmap_filter_info" | 发布 costmap filter 信息的话题。 |
| `mask_topic` | string | "filter_mask" | 发布 filter mask 的话题。该参数值应与用于发布 filter mask 的 Map Server 的 `topic_name` 参数一致。 |
| `base` | double | 0.0 | `OccupancyGrid` mask 值到 filter 空间值的线性转换基数，计算方式为：`filter_space_value = base + multiplier * mask_value` |
| `multiplier` | double | 1.0 | `OccupancyGrid` mask 值到 filter 空间值的线性转换乘数，计算方式为：`filter_space_value = base + multiplier * mask_value` |
| `bond_heartbeat_period` | double | 0.25 | lifecycle node bond 机制的发布周期（/bond 话题）。若小于等于 0.0 则禁用。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

## 示例（Example）

```
map_server:
  ros__parameters:
    yaml_filename: "turtlebot3_world.yaml"
    topic_name: "map"
    frame_id: "map"
    introspection_mode: "disabled"

map_saver:
  ros__parameters:
    save_map_timeout: 5.0
    free_thresh_default: 0.25
    occupied_thresh_default: 0.65
    introspection_mode: "disabled"

costmap_filter_info_server:
  ros__parameters:
    type: 1
    filter_info_topic: "costmap_filter_info"
    mask_topic: "filter_mask"
    base: 0.0
    multiplier: 0.25

```

---

返回 [Configuration Guide](../../index.md)
