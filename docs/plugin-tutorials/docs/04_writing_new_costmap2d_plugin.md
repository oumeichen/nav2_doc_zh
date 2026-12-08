# 编写新的 Costmap2D Plugin（Writing a New Costmap2D Plugin）

> 原文：[Writing a New Costmap2D Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_costmap2d_plugin.html)  
> 所属：[Plugin Tutorials](../index.md)

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/plugin_tutorials/writing_new_costmap2d_plugin/assets/gradient_layer_preview.gif" alt="gradient_layer_preview.gif" width="800">

</p>

## 概述（Overview）

本教程展示如何为 Costmap2D 创建简单的 [plugin](http://wiki.ros.org/pluginlib)。

开始教程前，请先观看 [视频](https://vimeo.com/106994708)，其中包含 Costmap2D layer 设计及 plugin 基本运行原理的介绍。

## 前置要求（Requirements）

假定已安装或本地编译 ROS 2、Gazebo 和 TurtleBot3 包。请确保 Nav2 项目也已本地编译，如 [Build and Install](../../development-guides/01_build_and_install/index.md) 中所述。

## 教程步骤（Tutorial Steps）

### 1- 编写新的 Costmap2D plugin

本示例将创建一个 costmap plugin，在 costmap 中放置重复的 cost gradient。本教程带注释的代码位于 [navigation2_tutorials](https://github.com/ros-navigation/navigation2_tutorials) 仓库的 `nav2_gradient_costmap_plugin` ROS 2 包中。编写 Costmap2D 的 layer plugin 时可参考该包。

plugin 类 `nav2_gradient_costmap_plugin::GradientLayer` 继承自基类 `nav2_costmap_2d::Layer`：

```
namespace nav2_gradient_costmap_plugin
{

class GradientLayer : public nav2_costmap_2d::Layer
```

基类提供 costmap layer plugin 的虚方法 API。`LayeredCostmap` 在运行时调用这些方法。方法列表、说明及 plugin 代码中是否必须实现如下：

| 虚方法 | 方法说明 | 必须重写？ |
| --- | --- | --- |
| `onInitialize()` | 在 plugin 初始化结束时调用。通常声明 ROS 参数，并在此完成所需初始化。 | 否 |
| `updateBounds()` | 询问 plugin 需要更新 costmap layer 的哪个区域。有 3 个输入参数：robot 位置和朝向；4 个输出参数：指向 window bounds 的 pointer。这些 bounds 用于性能优化：仅更新有新信息的 window 区域，避免每次迭代更新整个 costmap。 | 是 |
| `updateCosts()` | 每次需要重新计算 costmap 时调用。仅在 bounds window 内更新 costmap layer。有 4 个输入参数：计算 window bounds；1 个输出参数：指向结果 costmap `master_grid` 的引用。`Layer` 类为 plugin 提供内部 costmap `costmap_` 用于更新。`master_grid` 应在 window bounds 内使用以下更新方法之一更新：`updateWithAddition()`、`updateWithMax()`、`updateWithOverwrite()` 或 `updateWithTrueOverwrite()`。 | 是 |
| `matchSize()` | 每次 map 尺寸变化时调用。 | 否 |
| `onFootprintChanged()` | 每次 footprint 变化时调用。 | 否 |
| `reset()` | 可包含 costmap reset 期间执行的任意代码。 | 是 |
| `isClearable()` | 询问 plugin 是否应在 clearing 操作期间处理。 | 是 |

本示例中各方法功能如下：

- `GradientLayer::onInitialize()` 声明 ROS 参数及其默认值：

```
node->declare_or_get_parameter(name_ + "." + "enabled", true);
```

并设置 `need_recalculation_` bounds 重算标志：

```
need_recalculation_ = false;
```

- `GradientLayer::updateBounds()` 在 `need_recalculation_` 为 `true` 时重新计算 window bounds，并无论 `need_recalculation_` 值如何都会更新它们。

- `GradientLayer::updateCosts()` — 在此方法中 gradient 直接写入结果 costmap `master_grid`，不与先前 layer 合并。这等价于使用内部 `costmap_` 然后调用 `updateWithTrueOverwrite()`。master costmap 的 gradient 生成 algorithm 如下：

```
int gradient_index;
for (int j = min_j; j < max_j; j++) {
  // Reset gradient_index each time when reaching the end of re-calculated window
  // by OY axis.
  gradient_index = 0;
  for (int i = min_i; i < max_i; i++) {
    int index = master_grid.getIndex(i, j);
    // setting the gradient cost
    unsigned char cost = (LETHAL_OBSTACLE - gradient_index*GRADIENT_FACTOR)%255;
    if (gradient_index <= GRADIENT_SIZE) {
      gradient_index++;
    } else {
      gradient_index = 0;
    }
    master_array[index] = cost;
  }
}
```

其中 `GRADIENT_SIZE` 是每个 gradient 周期的 map cell 数量，`GRADIENT_FACTOR` 是每步 costmap 值的递减量：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/plugin_tutorials/writing_new_costmap2d_plugin/assets/gradient_explanation.png" alt="gradient_explanation.png" width="800">

</p>

这些参数在 plugin 头文件中定义。

- `GradientLayer::onFootprintChanged()` 仅重置 `need_recalculation_` 值。

- `GradientLayer::reset()` 方法为空：本示例 plugin 未使用。由于父类 `Layer` 的纯虚函数 `reset()` 必须重写，因此保留。

- `GradientLayer::isClearable()` 返回 `false`，因为本 plugin 不可 clear。

### 2- 导出并构建 GradientLayer plugin

编写的 plugin 将作为其基本父类在运行时加载，然后由 plugin 处理模块（costmap2d 中为 `LayeredCostmap`）调用。pluginlib 在运行时打开给定 plugin 并提供导出类的方法供调用。类导出机制告知 pluginlib 在这些调用期间应使用哪个基类，从而在不了解应用源码或重新编译的情况下通过 plugin 扩展应用。

本示例中，`nav2_gradient_costmap_plugin::GradientLayer` plugin 类应作为 `nav2_costmap_2d::Layer` 基类动态加载。注册方式如下：

- plugin 类应以加载类的基类类型注册。为此需在组成 plugin 库的任意源文件中添加特殊宏 `PLUGINLIB_EXPORT_CLASS`：

```
#include "pluginlib/class_list_macros.hpp"
PLUGINLIB_EXPORT_CLASS(nav2_gradient_costmap_plugin::GradientLayer, nav2_costmap_2d::Layer)
```

这部分通常放在编写 plugin 类的 cpp 文件末尾（本示例为 `gradient_layer.cpp`）。通常放在文件末尾，但技术上也可放在文件顶部。

- plugin 信息应存入 plugin 描述文件。使用 plugin 包中的独立 XML（本示例为 `gradient_plugins.xml`），包含以下信息：

  - `path`：plugin 所在库的路径和名称
  - `name`：`plugin_types` 参数中引用的 plugin 类型（详见下一节）。可任意命名
  - `type`：源码中带 namespace 的 plugin 类
  - `basic_class_type`：plugin 类所派生的基类
  - `description`：plugin 的文本描述

```
<library path="nav2_gradient_costmap_plugin_core">
  <class type="nav2_gradient_costmap_plugin::GradientLayer" base_class_type="nav2_costmap_2d::Layer">
    <description>This is an example plugin which puts repeating costs gradients to costmap</description>
  </class>
</library>
```

通过在 `CMakeLists.txt` 中包含 `pluginlib_export_plugin_description_file()` cmake 函数导出 plugin。该函数将 plugin 描述文件安装到 `share` 目录，并设置 ament index，使 plugin 描述 XML 可作为所选类型的 plugin 被发现：

```
pluginlib_export_plugin_description_file(nav2_costmap_2d gradient_layer.xml)
```

plugin 描述文件还需添加到 `package.xml`。`costmap_2d` 是接口定义的包（本例为 `Layer`），需要 xml 文件路径：

```
<export>
  <costmap_2d plugin="${prefix}/gradient_layer.xml" />
  ...
</export>
```

完成后，将 plugin 包放入某个 ROS 2 workspace 的 `src` 目录，编译 plugin 包（`colcon build --packages-select nav2_gradient_costmap_plugin --symlink-install`），并在需要时 source `setup.bash`。

现在 plugin 已可使用。可通过以下命令验证是否成功注册：

```
$ ros2 plugin list
```

应看到类似如下输出：

```
nav2_gradient_costmap_plugin:
      Plugin(name='nav2_gradient_costmap_plugin::GradientLayer', type='nav2_gradient_costmap_plugin::GradientLayer', base='nav2_costmap_2d::Layer')
```

### 3- 在 Costmap2D 中启用 plugin

下一步需要告知 Costmap2D 新 plugin 的存在。为此应将 plugin 添加到 `nav2_params.yaml` 中 `local_costmap` / `global_costmap` 的 `plugin_names` 和 `plugin_types` 列表（可选），以便在 Controller/Planner Server 运行时启用。`plugin_names` 列表包含 plugin 对象的名称，可任意命名。`plugin_types` 包含 `plugin_names` 中列出的对象类型，这些类型应对应 plugin 描述 XML 文件中 plugin 类的 `name` 字段。

> **注意**  
> 对于 Galactic 及更高版本，`plugin_names` 和 `plugin_types` 已替换为单个 `plugins` string vector 用于 plugin 名称。类型现定义在 `plugin_name` namespace 的 `plugin:` 字段中（例如 `plugin: MyPlugin::Plugin`）。代码块中的行内注释将帮助你理解这一变化。

例如：

```
--- a/nav2_bringup/bringup/params/nav2_params.yaml
+++ b/nav2_bringup/bringup/params/nav2_params.yaml
@@ -124,8 +124,8 @@ local_costmap:
       width: 3
       height: 3
       resolution: 0.05
-      plugins: ["obstacle_layer", "voxel_layer", "inflation_layer"]
+      plugins: ["obstacle_layer", "voxel_layer", "gradient_layer"]
       robot_radius: 0.22
       inflation_layer:
         cost_scaling_factor: 3.0
@@ -171,8 +171,8 @@ global_costmap:
       robot_base_frame: base_link
       global_frame: map
-      plugins: ["static_layer", "obstacle_layer", "voxel_layer", "inflation_layer"]
+      plugins: ["static_layer", "obstacle_layer", "voxel_layer", "gradient_layer"]
       robot_radius: 0.22
       resolution: 0.05
       obstacle_layer:
```

YAML 文件还可包含每个 plugin 的参数列表（如有），以 plugin 对象名称标识。

注意：可同时加载多个相同类型的 plugin 对象。此时 `plugin_names` 列表应包含不同的 plugin 名称，而 `plugin_types` 保持相同类型。例如：

```
plugins: ["obstacle_layer", "gradient_layer_1", "gradient_layer_2"]
```

此时每个 plugin 对象在 YAML 文件中有各自的参数树，例如：

```
gradient_layer_1:
  plugin: nav2_gradient_costmap_plugin::GradientLayer # In Iron and older versions, "/" was used instead of "::"
  enabled: True
  ...
gradient_layer_2:
  plugin: nav2_gradient_costmap_plugin::GradientLayer # In Iron and older versions, "/" was used instead of "::"
  enabled: False
  ...
```

> **注意**  
> 配置中 plugin 的列出顺序很重要，因为它决定了它们应用到 costmap 的顺序。例如，若 inflation layer 列在 range layer 之前，range layer 添加到 costmap 的 obstacle 将不会被 inflation。

### 4- 运行 GradientLayer plugin

运行已启用 Nav2 的 Turtlebot3 仿真。详细说明见 [Getting Started](../../getting-started/index.md)。快捷命令如下：

```
$ ros2 launch nav2_bringup tb3_simulation_launch.py
```

然后在 RViz 中点击顶部的 "2D Pose Estimate" 按钮，在地图上指定位置，如 [Getting Started](../../getting-started/index.md) 所述。机器人将在地图上定位，结果应如下所示。可见 gradient costmap，以及两点：`GradientLayer::updateCosts()` 在其 bounds 内动态更新的 costmap，以及被 gradient 弯曲的 global path：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/plugin_tutorials/writing_new_costmap2d_plugin/assets/gradient_layer_run.png" alt="gradient_layer_run.png" width="800">

</p>

---

返回 [Plugin Tutorials](../index.md)
