# 路径图生成

> 原文：[Route Graph Generation](https://docs.nav2.org/tutorials/docs/route_server_tools/route_graph_generation.html)  
> 所属：[General Tutorials](../../index.md)

## 目录

- [概述](#概述)
- [环境要求](#环境要求)
- [教程步骤](#教程步骤)

## 概述

本教程引导用户为 Nav2 Route Server 生成路径图。

## 环境要求

请按照 [https://www.qgis.org/en/site/forusers/download.html](https://www.qgis.org/en/site/forusers/download.html) 安装 QGIS。

## 教程步骤

### 1- 创建新的 QGIS 项目

打开 QGIS 并通过选择 Project → New 创建新项目。通过选择 Project → Save As 保存项目。通过选择 Project → Properties → CRS 设置项目坐标参考系统。将坐标系统设为 WGS 84 / Pseudo-Mercator 并点击 OK。

> **注意**  
> WGS 84 / Pseudo-Mercator 是少数可用的坐标系统之一。有关坐标参考系统的更多信息，请参阅 [https://docs.qgis.org/3.22/en/docs/gentle_gis_introduction/coordinate_reference_systems.html](https://docs.qgis.org/3.22/en/docs/gentle_gis_introduction/coordinate_reference_systems.html)。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/coordinate_reference_system.png" alt="coordinate_reference_system.png" width="800">

### 2- 设置坐标系统

默认情况下，导入的栅格图像原点在左上角，x 轴向右，y 轴向上。要正确设置原点和分辨率，我们需要对栅格图像进行地理配准。每个控制点将像素位置映射到空间参考。

例如，假设您有一个 100×200 的栅格图像，分辨率为 0.05，原点在左下角。第一个控制点可以是 (0, -200)px → (0, 0)m。(0, -200)px 是像素坐标系中的左下角，(0, 0)m 是空间坐标系中的坐标。这通常是 ROS 地图的惯例。第二个控制点选择图像左上角，对应原始 (0, 0)px。空间坐标系中的关联坐标可通过分辨率将像素转换为米来计算。本例中为 (0, 0)px → (0, 10)m，其中 10 m = 200 px × 0.05 m/px。最后一个控制点是右下角：(100, -200)px → (5, 0)m。建议将地图原点设为图像左下角（在 `map.yaml` 中为 `[0.0, 0.0, 0.0]`），以简化此过程。

要对图像进行地理配准，选择 Raster → Georeferencer。将 Transformation Settings 中的 Transformation type 设为 Linear，Target SRS 设为 WGS 84 / Pseudo-Mercator，并设置 Output Raster 的所需路径。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/transformation_settings.png" alt="transformation_settings.png" width="800">

选择要地理配准的栅格图像，通过选择 Add Point 并点击栅格图像来放置控制点。可在控制点表中点击并输入新值来修改控制点。对控制点满意后，选择 Start Transformation 应用变换。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/georeferencer.png" alt="georeferencer.png" width="800">

关闭窗口。将刚创建的地理配准栅格文件拖放到图层面板中。默认情况下，这应是一个 tiff 文件。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/raster_layer.png" alt="raster_layer.png" width="800">

要验证变换是否成功，在栅格图像上移动鼠标，查看窗口底部显示的坐标。

### 3- 添加节点

地理配准栅格图层完成后，我们可以开始放置节点。

选择 Layer → Create Layer → New ShapeFile Layer。将 shapefile 图层设置中的 File name 设为 nodes，Geometry type 设为 Point，坐标系统设为 WGS 84 / Pseudo-Mercator。按 OK。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/node_layer.png" alt="node_layer.png" width="800">

要使 id 字段自动递增，右键点击图层并选择 Properties → Attribute Form。展开 Fields 下拉菜单并选择 id。点击 Default value 字段对面的 Expression Dialog 图标。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/attribute_form.png" alt="attribute_form.png" width="800">

在 Expression Dialog 中选择 Import user expressions，导入 nav2 route 模块 scripts 目录中的 increment_node_id.json。展开 User expressions 并双击 increment_node_id。表达式应显示在左侧窗口中。点击 OK 保存表达式并退出 Expression Dialog。然后点击 Apply 和 OK，保存并退出 Attributes Form。每次添加新节点时，节点 id 将递增 1。第一个节点 id 为 0。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/expression_dialog.png" alt="expression_dialog.png" width="800">

点击节点图层，然后选择铅笔图标代表的 Toggle Editing 开始编辑图层。选择 Add Point Feature 添加点。在主窗口中点击开始添加节点。每次添加节点时，会弹出带有自动递增 id 的窗口。按 OK 继续放置点。完成后，取消「Toggle Editing」并保存更改。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/nodes.png" alt="nodes.png" width="800">

> **注意**  
> 默认情况下，若删除节点，id 列表不会更新。若删除单个或多个节点，如何更新 id 由用户自行决定。任何新添加的节点将继续基于最高 id 递增，以确保现有节点不会自动重新编号，避免破坏用户对图结构的隐含认知。用户可通过节点放置后的弹出窗口或 Attribute Table 覆盖此值。要删除图层中的要素，右键点击图层并选择 Open Attribute Table。点击 Target Multi Edit Mode，选择要删除的要素，然后点击垃圾桶图标。

### 4- 添加边

现在可以创建边图层。选择 Layer → Create Layer → New ShapeFile Layer。将 shapefile 图层设置中的 File name 设为 edges，Geometry type 设为 LineString，坐标系统设为 WGS 84 / Pseudo-Mercator。按 OK。要使 id 字段自动递增，请按照上述相同步骤操作，但将 increment_node_id.json 替换为 increment_edge_id.json。每次添加新边时，边 id 将递增 1。第一条边的 id 为 10000。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/edge_layer.png" alt="edge_layer.png" width="800">

要查看边的方向性，右键点击边图层并选择 Properties。点击 Symbology → Simple Line，将 Symbol layer type 更改为 Arrow。点击 Ok。您现在应能看到每条线的箭头。请注意，路径图中的所有边都是定向的，因此若需要双向连接，应创建反向的副本。

点击边图层，然后点击铅笔图标代表的 Toggle Editing 开始编辑图层。选择 Add Line Feature 添加边。在主窗口中点击两次开始添加边（第一个点是起点，第二个点是终点）。添加完两个点后，在任意位置按右键，等待保存提示出现。边的位置必须与节点位置完全匹配，因此若默认未启用 Snapping，请通过 Views → Toolbars → Snapping Toolbar 启用，并按下 Magnet 图标。完成后，取消「Toggle Editing」并保存更改。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/edges.png" alt="edges.png" width="800">

### 5- 关联节点与边

有了节点和边图层后，我们可以将节点 ID 与边 ID 关联。选择 Database → DB manager。展开 Virtual layers 并展开 Project layers。点击左上角脚本图标打开 SQL 窗口。在 SQL 窗口中通过选择 Load File 加载 generate_start_and_end_id.sql。该脚本位于 nav2_route 模块的 scripts 目录中。执行脚本。勾选 Load as new layer 框并点击 Load 加载新图层。该脚本通过匹配节点点来关联线串的起点和终点。然后右键点击图层，选择 Export → Save Feature As，将图层导出为 ShapeFile。将 format 类型更改为 ESRI Shapefile，命名文件，并验证坐标参考系统为 WGS 84 / Pseudo-Mercator。按 OK。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation/assets/db_manager.png" alt="db_manager.png" width="800">

### 6- 导出为 GeoJSON

现在我们可以将节点和边图层导出为 geojson 文件。在 nav2_route 模块的 scripts 目录中执行 `export_shapefiles.py <prefix_of_file> <path_to_edges_shapefile> <path_to_nodes_shapefile>`。该脚本将节点和边 shapefile 转换为 geojson 文件。

### 7- 完成

您的路径图已可供 Nav2 Route 使用！若希望向路径图添加节点或边，请编辑图层并从第 5 步重复流程以重新生成路径图。若要调整路径图，请确保节点和边图层的 Editing 已开启。然后选择 Vertex Tool (all Layers) 并开启 Topological Editing。从第 5 步重复流程以重新生成路径图。

祝路由愉快！
