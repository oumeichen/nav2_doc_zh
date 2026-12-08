# 路径图生成 LIF Editor

> 原文：[Route Graph Generation LIF Editor](https://docs.nav2.org/tutorials/docs/route_server_tools/route_graph_generation_lif_editor.html)  
> 所属：[General Tutorials](../../index.md)

## 目录

- [概述](#概述)
- [环境要求](#环境要求)
- [教程步骤](#教程步骤)

## 概述

路径图也可使用 VDA LIF Editor 创建，这是一款基于 Web 的开源工具。该项目旨在以 VDA 定义的标准化格式展示平面图。使用 VDA LIF Editor，您可以同时生成 GeoJSON 和 LIF 格式。

- 网站：[https://vda5050-lif-editor.vercel.app/](https://vda5050-lif-editor.vercel.app/)
- GitHub：[https://github.com/bekirbostanci/vda5050_lif_editor](https://github.com/bekirbostanci/vda5050_lif_editor)

## 环境要求

这是一款在线 Web 工具，无需安装。您可以直接在浏览器中使用。

## 教程步骤

### 1. 创建布局

点击左侧边栏「Layout」部分下的「Edit」按钮。这将打开一个新弹窗，您可以在其中编辑布局名称。点击「Save」按钮保存。

> **注意**  
> 创建布局后，您也可以更改布局名称。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/frame_name.png" alt="frame_name.png" width="800">

点击左侧边栏「Layout」部分下的「Edit」按钮。在弹窗中，使用「Background Image」部分上传您的平面图图像。上传图像后，会出现四个输入字段。以米为单位设置图像的宽度和高度，并指定原点坐标 (X, Y)。原点是图像的左下角。点击「Save」按钮保存并关闭弹窗。

> **注意**  
> 如果看不到图像，请缩小地图并检查图像的原点位置。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/setup_coordinate_system.png" alt="setup_coordinate_system.png" width="800">

### 2. 节点操作

#### 添加节点

现在您可以在地图上添加节点。有两种方式：

- 直接在地图上点击添加节点。这将自动创建一个节点。若要更改其属性，请点击该节点并在右侧边栏中编辑其信息。
- 点击左侧边栏「Create Item」部分下的「Node」按钮。这会在右侧边栏显示「Create Node」部分。填写节点详细信息并点击「Save」创建节点。

> **注意**  
> 如果「Fast Create」开关处于开启状态，则无法使用右侧边栏（方法 2）创建节点。您必须先关闭该开关。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/add_node.png" alt="add_node.png" width="800">

#### 删除节点

要删除节点，请点击该节点（选中的节点周围会出现橙色发光边框），然后点击右侧边栏中的「Delete」按钮。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/delete_node.png" alt="delete_node.png" width="800">

### 3. 边操作

#### 添加边

现在我们可以向地图添加边。有两种创建边的方式：

- 选择一个节点，在右侧边栏的「Connected Nodes」输入框中输入目标节点 ID，并从列表中选择该节点。这将在所选节点和目标节点之间创建一条边。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/add_edge_normal.png" alt="add_edge_normal.png" width="800">

- 如果「Fast Create」开关处于开启状态，点击地图会自动将新节点连接到先前选中的节点。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/add_edge_fast_create.png" alt="add_edge_fast_create.png" width="800">

#### 删除边

要删除边，请点击该边（边的颜色会变为橙色），然后点击右侧边栏中的「Delete」按钮。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/delete_edge.png" alt="delete_edge.png" width="800">

### 4. 查看 GeoJSON

点击顶部栏的「ROS」菜单按钮查看生成的 GeoJSON。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/check_geojson.png" alt="check_geojson.png" width="800">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/check_geojson_1.png" alt="check_geojson_1.png" width="800">

### 5. 导出为 GeoJSON

现在您可以将节点和边图层导出为 GeoJSON 文件。点击顶部栏的「Save」按钮，然后选择「Export ROS GeoJSON」。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/route_graph_generation_lif_editor/assets/export_geojson.png" alt="export_geojson.png" width="800">

### 6. 完成

您的路径图现在已可供 Nav2 Route 使用！如果以后需要编辑路径图，您还应导出 LIF 文件。点击顶部栏的「Save」按钮并选择「Export LIF」。要编辑，请在 VDA LIF Editor 中重新打开 LIF 文件并进行更改。您也可以将 LIF 文件重新导出为 GeoJSON。

祝路由愉快！
