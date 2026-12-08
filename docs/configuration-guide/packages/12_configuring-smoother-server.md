# 配置 Smoother Server（Configuring Smoother Server）

> 原文：[Configuring Smoother Server](https://docs.nav2.org/configuration/packages/configuring-smoother-server.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_smoother)。

Smoother Server 实现了处理路径平滑请求的服务器，并托管实现各种 C++ smoother 的插件向量。该服务器暴露平滑 action 接口，多个 smoother 共享 costmap 和 TF buffer 等资源。

## Smoother Server 参数（Smoother Server Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `costmap_topic` | string | "global_costmap/costmap_raw" | 用于碰撞检测的原始 costmap 话题。 |
| `footprint_topic` | string | "global_costmap/published_footprint" | costmap 坐标系中的 footprint 话题。 |
| `transform_tolerance` | double | 0.1 | TF 变换容差。 |
| `robot_base_frame` | string | "base_link" | 机器人基座坐标系。 |
| `smoother_plugins` | vector\<string\> | {"nav2_smoother::SimpleSmoother"} | 要使用的插件名称列表，也与 action server 名称对应。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `bond_heartbeat_period` | double | 0.25 | lifecycle node bond 机制的发布周期（/bond 话题）。若小于等于 0.0 则禁用。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

> **注意**
>
> 此列表中定义的每个插件命名空间都需要有一个 `plugin` 参数，用于指定要在该命名空间中加载的插件类型。

示例：

```
smoother_server:
  ros__parameters:
    smoother_plugins: ["simple_smoother", "curvature_smoother"]
    curvature_smoother:
      plugin: "nav2_ceres_costaware_smoother/CeresCostawareSmoother"
    simple_smoother:
      plugin: "nav2_smoother::SimpleSmoother"

```

## 示例（Example）

```
smoother_server:
  ros__parameters:
    costmap_topic: global_costmap/costmap_raw
    footprint_topic: global_costmap/published_footprint
    robot_base_frame: base_link
    transform_tolerance: 0.1
    smoother_plugins: ["simple_smoother"]
    simple_smoother:
      plugin: "nav2_smoother::SimpleSmoother"
      tolerance: 1.0e-10
      do_refinement: True

```

---

返回 [Configuration Guide](../index.md)
