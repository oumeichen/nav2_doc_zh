# 配置 Planner Server（Configuring Planner Server）

> 原文：[Configuring Planner Server](https://docs.nav2.org/configuration/packages/configuring-planner-server.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_planner)。

Planner Server 实现了处理导航栈规划请求的服务器，并托管插件实现映射。它会接收目标与要使用的 planner 插件名称，并调用相应插件计算到目标的路径。它还托管全局 costmap。

## 参数（Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `planner_plugins` | vector\<string\> | ['GridBased'] | 用于参数映射和处理请求的插件名称列表。 |
| `allow_partial_planning` | bool | false | 允许 planner server 在通过 poses 规划时，即使存在障碍物也输出部分路径。否则默认情况下 planner 会失败并中止规划请求。 |
| `expected_planner_frequency` | double | 20.0 | 期望的 planner 频率。若当前频率低于期望频率，将显示警告消息。 |
| `bond_heartbeat_period` | double | 0.25 | lifecycle node bond 机制的发布周期（/bond 话题）。若小于等于 0.0 则禁用。 |
| `costmap_update_timeout` | double | 1.0 | 规划请求前 costmap 完全更新的超时值（秒）。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

> **注意**
>
> 此列表中定义的每个插件命名空间都需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的插件类型。

示例：

```
planner_server:
  ros__parameters:
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_navfn_planner::NavfnPlanner" # In Iron and older versions, "/" was used instead of "::"

```

## 默认插件（Default Plugins）

当未覆盖 `planner_plugins` 参数时，将加载以下默认插件：

| 命名空间 | 插件 |
| --- | --- |
| "GridBased" | "nav2_navfn_planner::NavfnPlanner" |

## 示例（Example）

```
planner_server:
  ros__parameters:
    allow_partial_planning: false
    expected_planner_frequency: 20.0
    costmap_update_timeout: 1.0
    introspection_mode: "disabled"
    planner_plugins: ['GridBased']
    GridBased:
      plugin: 'nav2_navfn_planner::NavfnPlanner' # In Iron and older versions, "/" was used instead of "::"

```

---

返回 [Configuration Guide](../index.md)
