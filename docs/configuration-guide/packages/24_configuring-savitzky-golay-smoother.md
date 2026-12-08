# Savitzky-Golay Smoother（Savitzky-Golay 平滑器）

> 原文：[Savitzky-Golay Smoother](https://docs.nav2.org/configuration/packages/configuring-savitzky-golay-smoother.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_smoother)。

Savitzky-Golay Smoother 是 Smoother Server 的一个插件，接收输入路径并使用基于 [Savitzky-Golay 滤波器](https://en.wikipedia.org/wiki/Savitzky%E2%80%93Golay_filter) 的简单快速平滑技术进行处理。它采用数字信号处理技术，旨在降低扭曲参考信号（此处为路径）的噪声。

它适用于各类规划器，尤其适用于 NavFn 以去除路径末端可能出现的微小伪影，或用于 Theta* 以在不改变主路径的前提下略微柔化视线（Line of Sight）线段之间的过渡。它非常快（<< 1ms），因此推荐作为可能产生轻微不连续性的规划器的默认选项。然而，它无法平滑较大尺度的不连续、振荡或改善整体平滑度；对于这些情况，请使用其他提供的 smoother 插件。它还会在平滑后提供路径点的估计朝向向量。

该算法是确定性的且参数较少。下图中，NavFn 梯度下降产生的一些异常点被 smoother 在路径中段和末端平滑掉，同时仍保留路径的原始特征。

<img src="https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/smoother_plugins/savitzky_golay_smoother/assets/savitzky_golay_example.png" alt="savitzky-golay-example.png" width="800">

## Savitzky-Golay Smoother 参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `window_size` | int | 7 | 平滑窗口大小。必须为奇数整数，最小值为 3。 |
| `poly_order` | int | 3 | 在每个平滑窗口中用于拟合样本的多项式阶数。 |
| `do_refinement` | bool | True | 是否对平滑结果再平滑 `refinement_num` 次以获得更好结果。 |
| `refinement_num` | int | 2 | 递归平滑区段的次数。 |
| `enforce_path_inversion` | bool | True | 是否将输入路径的不连续视为可行规划产生的路径折返并予以保留，还是对其平滑。Smac Planner 可行规划器建议保持开启，NavFn 或 Route Server 可考虑关闭。 |

## 示例

```
smoother_server:
  ros__parameters:
    costmap_topic: global_costmap/costmap_raw
    footprint_topic: global_costmap/published_footprint
    robot_base_frame: base_link
    transform_tolerance: 0.1
    smoother_plugins: ["savitzky_golay_smoother"]
    savitzky_golay_smoother:
      plugin: "nav2_smoother::SavitzkyGolaySmoother"
      window_size: 7
      poly_order: 3
      do_refinement: True
      refinement_num: 2
      enforce_path_inversion: True

```
