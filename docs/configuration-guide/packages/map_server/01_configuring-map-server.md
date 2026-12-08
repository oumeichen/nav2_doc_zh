# 配置 Map Server（Configuring Map Server）

> 原文：[Configuring Map Server](https://docs.nav2.org/configuration/packages/map_server/configuring-map-server.html)  
> 所属：[Configuration Guide](../../index.md)

Map Server 实现了处理导航栈地图加载请求的服务器，并托管地图话题。

## Map Server 参数（Map Server Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `yaml_filename` | string | N/A | 地图 YAML 文件路径。说明（Rolling + Iron-Turtle 起）：该参数可从 yaml 文件设置，也可通过 launch 配置参数 `map` 设置。若在 launch 命令行 / launch 配置默认值中设置，将覆盖 yaml 默认值。若要在 yaml 中指定地图文件，请移除 launch 默认值，以免 Nav2 默认 launch 文件覆盖它。Iron 之前：`yaml_filename` 必须在 yaml 中设置（即使是占位值），以便 launch 脚本用 launch 值覆盖。 |
| `topic_name` | string | "map" | 发布已加载地图的话题。 |
| `frame_id` | string | "map" | 发布已加载地图的坐标系。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |

---

返回 [Configuration Guide](../../index.md)
