# 配置 Map Saver（Configuring Map Saver）

> 原文：[Configuring Map Saver](https://docs.nav2.org/configuration/packages/map_server/configuring-map-saver.html)  
> 所属：[Configuration Guide](../../index.md)

Map Saver 服务器在后台运行，根据服务请求保存地图。也提供类似 ROS 1 的 map saver CLI，用于单次地图保存。

## Map Saver 参数（Map Saver Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `save_map_timeout` | int | 2.0 | 尝试保存地图的超时时间（秒）。 |
| `free_thresh_default` | double | 0.25 | 占用栅格中自由空间的最大概率阈值。 |
| `occupied_thresh_default` | double | 0.65 | 占用栅格中占用空间的最小概率阈值。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |

---

返回 [Configuration Guide](../../index.md)
