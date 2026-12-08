# Simple Smoother（简单平滑器）

> 原文：[Simple Smoother](https://docs.nav2.org/configuration/packages/configuring-simple-smoother.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_smoother)。

Simple Smoother 是 Smoother Server 的一个插件，接收输入路径并使用简单快速的平滑技术进行处理。它对初始路径点与平滑后的路径点进行加权，在保留路径高层特征的同时减少振荡或锯齿状特征。

建议**仅**与不可行（如 2D）规划器配合使用，因为该算法会破坏任何运动学可行条件。对于可行路径，建议改用 Constrained Smoother 插件。

## Simple Smoother 参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `tolerance` | double | 1.0e-10 | 路径上参数值的变化量，达到该阈值时终止平滑。 |
| `do_refinement` | bool | True | 是否递归平滑已平滑的路径以进一步改善质量。 |
| `refinement_num` | int | 2 | 递归尝试平滑的次数，必须 `>= 1`。 |
| `max_its` | int | 1000 | 终止前尝试平滑的最大迭代次数。 |
| `w_data` | double | 0.2 | 应用于给定路径数据的权重（约束路径）。 |
| `w_smooth` | double | 0.3 | 应用于平滑路径的权重（使路径更平滑）。 |
| `enforce_path_inversion` | bool | True | 是否将输入路径的不连续视为可行规划产生的路径折返并予以保留，还是对其平滑。Smac Planner 可行规划器建议保持开启，NavFn 或 Route Server 可考虑关闭。 |

## 示例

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
      refinement_num: 2
      max_its: 1000
      w_data: 0.2
      w_smooth: 0.3
      enforce_path_inversion: True

```
