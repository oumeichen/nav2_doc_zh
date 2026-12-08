# Route Server 工具

> 原文：[Route Server Tools](https://docs.nav2.org/tutorials/docs/route_server_tools.html)  
> 所属：[General Tutorials](../index.md)

Route Server 工具是 Nav2 生态系统中用于创建、编辑和管理路径图（route graph）的重要组件。路径图表示机器人在环境中可沿行的有效路径，由节点（路点）和边（路点之间的连接）组成。这些工具简化了为机器人导航定义首选路径和限制区域的过程。

与自由空间规划不同，基于路径的导航确保机器人沿特定的预定义路径行驶，这在以下场景中特别有用：

- 必须遵循特定路线的工业环境
- 需要结构化移动模式的仓库作业
- 存在限制区域或首选路径的设施
- 预定义路径有助于避免冲突的多机器人协调场景
- 大规模户外城市或自然环境

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/assets/route_homepage_demo.gif" alt="route_homepage_demo.gif" width="800">

在 RViz 中可视化 Turtlebot4 Gazebo 仿真环境下 Nav2 路径工具的演示。

## 提供的工具

- [使用 Nav2 Route Tool](route_server_tools/01_navigation2_route_tool.md)
- [路径图生成 LIF Editor](route_server_tools/02_route_graph_generation_lif_editor.md)
- [路径图生成](route_server_tools/03_route_graph_generation.md)
- [SWAGGER 路径图生成](route_server_tools/04_swagger_generation.md)

## 说明

Nav2 Route Server 提供多种用于创建和编辑路径图的工具：

- **Nav2 Route Tool**：Rviz 面板，允许用户在 ROS 2 环境中直接创建、编辑和管理路径图。支持加载现有图、添加/编辑/删除节点和边，以及将更改保存到文件。
- **VDA LIF Editor**：基于 Web 的工具，允许用户使用平面图图像创建路径图。可同时生成 GeoJSON 和 LIF 格式，特别适用于标准化路径创建。无需安装，在 Web 浏览器中运行即可。
- **手动路径图生成**：对于偏好直接编辑文件的用户，可使用 QGIS 以 GeoJSON 格式手动创建路径图。此方法对图结构控制最精细，但需要了解 GeoJSON 格式。
- **Swagger 生成**：使用 GPU 辅助几何技术从栅格图像自动生成路径图，适用于非结构化、半结构化环境，或不需要特定车道和手动标注的应用。

请根据您的工作流程和需求选择最合适的工具。

## 演示

Turtlebot4 Gazebo 仿真（Depot 和 Warehouse 地图）中提供了完整 Route Server 的演示。要运行演示，请执行以下命令：

```
ros2 launch nav2_simple_commander route_example_launch.py
```

默认情况下，这会在 depot 地图中将 Turtlebot4 初始化在第 3 个节点，并导航至第 13 个节点。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/assets/route_depot_demo.gif" alt="route_depot_demo.gif" width="800">

Turtlebot4 在 depot 地图中从第 3 个节点移动至第 13 个节点。

若要在 warehouse 地图中运行演示，可将 [route_example_launch.py](https://github.com/ros-navigation/navigation2/blob/main/nav2_simple_commander/launch/route_example_launch.py) 文件中的 `MAP_TYPE` 变量设为 `warehouse`，然后运行与上述相同的命令。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/assets/route_warehouse_demo.gif" alt="route_warehouse_demo.gif" width="800">

Turtlebot4 在 warehouse 地图中从第 0 个节点移动至第 61 个节点。

有关如何配置起点和终点节点或支持的地图的更多信息，请参阅 [Configuration Guide](https://docs.nav2.org/configuration/packages/configuring-route-server.html) 页面。
