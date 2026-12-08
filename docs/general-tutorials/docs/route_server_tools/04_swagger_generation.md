# SWAGGER 路径图生成

> 原文：[SWAGGER Route Graph Generation](https://docs.nav2.org/tutorials/docs/route_server_tools/swagger_generation.html)  
> 所属：[General Tutorials](../../index.md)

## 目录

- [概述](#概述)
- [环境要求](#环境要求)
- [教程步骤](#教程步骤)

## 概述

本教程引导用户使用 [NVIDIA 的 SWAGGER](https://github.com/nvidia-isaac/SWAGGER) 为 Nav2 Route Server 生成路径图。

## 环境要求

请按照 [https://github.com/nvidia-isaac/SWAGGER/](https://github.com/nvidia-isaac/SWAGGER/) 中的 README 安装说明安装 SWAGGER。

## 教程步骤

### 1- 生成 SWAGGER 路径图

第一步是从地图的栅格图像生成 swagger 路径图。这可以通过运行 `scripts` 目录中的 `generate_graph.py` 脚本来完成。这将输出两个文件：`graph.gml`（包含路径图结构）和 `graph.png`（显示叠加在栅格图像上的路径图可视化）。

```
python scripts/generate_graph.py \
    --map-path <path_to_map.png> \
    --resolution <meters_per_pixel> \
    --safety-distance <meters> \
    --output-dir <output_directory>
```

resolution 应设置为与生成占用栅格地图的 SLAM 会话中相同的值。safety distance 是路径图生成时与任何障碍物的最小距离。完成后，输出应类似于以下内容：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_swagger/assets/waypoint_graph.png" alt="waypoint_graph.png" width="800">

该过程通过以下步骤执行：

- 按安全距离对栅格图像进行卷积以创建安全掩码
- 对安全掩码进行骨架化以创建地图骨架
- 在卷积后的障碍物周围添加边界节点
- 在地图中心区域放置节点以填充空间
- 将边连接到骨架、中心和边界节点，并修剪无价值的边

### 2- 转换为 GeoJSON

要在 Nav2 Route 中使用此路径图，我们需要将其转换为 Nav2 Route Server 可解析的格式。SWAGGER 路径图格式是 GML 文件，Nav2 Route 无法直接使用。与其为 Route Server 创建新的专用解析器插件，我们将使用转换脚本将 GML 文件转换为 GeoJSON 格式。该脚本位于 SWAGGER 的 `integrations/nav2/tools` 目录中，可按如下方式运行：

```
python integrations/nav2/tools/gml_to_geojson.py <path_to_graph.gml>
```

输出将是与输入 GML 文件同目录下的 `graph.geojson` 文件。此转换填充 GeoJSON 中关于路径图的关键信息，并确保每条边在导航目的上为双向。

### 3- 与 Nav2 Route 配合使用！

此时，该文件已可供 Nav2 Route Server 使用。可通过 `nav2_bringup` 的 `graph` CLI 参数传递给您的应用，或由自定义 launch 或 Nav2 配置文件查找。

### 4- 演示

为演示，我们将使用 SWAGGER 提供的大型 Warehouse 地图。该地图可在 SWAGGER 仓库的 `maps` 目录中找到。您可以运行以下命令生成路径图并将其转换为 GeoJSON：

```
python scripts/generate_graph.py \
    --map-path maps/large_warehouse.png \
    --resolution 0.05 \
    --safety-distance 0.2 \
    --output-dir graphs

python integrations/nav2/tools/gml_to_geojson.py graphs/graph.gml
```

然后，我们为地图创建 `large_warehouse.yaml`，以便将其加载到 map server：

```
image: large_warehouse.png
mode: trinary
resolution: 0.05
origin: [0.0, 0.0, 0]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.25
```

在 Nav2 参数中更新 BT Navigator 参数，为此演示使用基于路径图的导航器：

```
bt_navigator:
  ...
  default_nav_to_pose_bt_xml: $(find-pkg-share nav2_bt_navigator)/behavior_trees/navigate_on_route_graph_w_recovery.xml
  ...
```

最后，启动 Nav2 的 Loopback 仿真 bringup，它使用简单的后端运动学仿真器用于研发和高层次测试，避免为此地图创建自定义 Gazebo 或 Isaac Sim 仿真：

```
ros2 launch nav2_bringup tb4_loopback_simulation_launch.py map:=/path/to/your/map.yaml graph:=/path/to/your/graph.geojson
```

[▶ 观看视频](https://www.youtube.com/watch?v=ppDY1Vd0cEQ)

祝路由愉快！
