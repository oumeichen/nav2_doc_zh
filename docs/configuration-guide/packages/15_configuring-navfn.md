# 配置 NavFn Planner（Configuring NavFn Planner）

> 原文：[NavFn Planner](https://docs.nav2.org/configuration/packages/configuring-navfn.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_navfn_planner)。

NavFn Planner 插件实现了基于波前 Dijkstra 或 A* 扩展的全向规划器。

`<name>` 是为该类型所选 planner 插件 ID。

## 参数（Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `<name>`.tolerance | double | 0.5 | 请求的目标位姿与路径终点之间的容差（米）。 |
| `<name>`.use_astar | bool | False | 是否使用 A*。若为 false，则使用 Dijkstra 扩展。 |
| `<name>`.allow_unknown | bool | True | 是否允许在未知空间中规划。 |
| `<name>`.use_final_approach_orientation | bool | false | 若为 true，规划器生成的路径最后一个位姿的朝向将设为接近朝向，即连接路径最后两点的向量方向。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

## 示例（Example）

```
planner_server:
  ros__parameters:
    planner_plugins: ['GridBased']
    GridBased:
      plugin: 'nav2_navfn_planner::NavfnPlanner' # In Iron and older versions, "/" was used instead of "::"
      use_astar: True
      allow_unknown: True
      tolerance: 1.0

```
