# 使用 Nav2 Route Tool

> 原文：[Using the Nav2 Route Tool](https://docs.nav2.org/tutorials/docs/route_server_tools/navigation2_route_tool.html)  
> 所属：[General Tutorials](../../index.md)

## 目录

- [概述](#概述)
- [前置要求](#前置要求)
- [教程步骤](#教程步骤)

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/navigation2_route_tool/assets/route_tool_demo.gif" alt="route_tool_demo.gif" width="800">

## 概述

Nav2 Route Tool 是一个 Rviz 面板，旨在简化 Nav2 Route Server 所用路径图的创建和编辑过程。与自由空间规划器不同，路径图为移动机器人在环境中导航提供了结构化路径。Route Tool 支持的操作包括：加载现有路径图、添加新节点和边、编辑现有节点和边、删除节点和边，以及将更改保存到新文件。完成本教程后，您应能熟练使用 Route Tool 创建和修改路径图。

## 前置要求

在使用 Route Tool 之前，您需要使用 slam_toolbox 包创建占用栅格地图。请按照[此教程](https://docs.nav2.org/tutorials/docs/navigation2_with_slam.html)中的说明生成并保存占用栅格地图。

## 教程步骤

要启动 Route Tool，请打开终端并运行：

```
ros2 launch nav2_rviz_plugins route_tool.launch.py yaml_filename:=/path/to/map.yaml
```

这会在左侧打开带有 Route Tool 面板的 Rviz，并在中央显示您的占用栅格地图。

### 加载路径图

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/navigation2_route_tool/assets/route_load.gif" alt="route_load.gif" width="800">

要加载现有路径图，请点击 Route Tool 面板左下角的加载按钮。这将打开文件浏览器，以便您导航到要加载的现有 geojson 文件。点击打开后，您应看到路径图叠加在占用栅格地图上。

### 添加节点和边

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/navigation2_route_tool/assets/route_add.gif" alt="route_add.gif" width="800">

要向路径图添加节点和边，请选择 Route Tool 面板的「Add」选项卡。然后选择「Node」选项并指定新节点的坐标来添加节点。坐标可以手动指定，也可以使用 Rviz 中的「Publish Point」功能。选定坐标后，点击「Create」按钮将节点添加到路径图。对于边，选择「Edge」选项并指定要连接的起始和结束节点 ID，流程相同。

### 编辑节点和边

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/navigation2_route_tool/assets/route_edit.gif" alt="route_edit.gif" width="800">

要编辑现有节点或边，请选择 Route Tool 面板的「Edit」选项卡。选择「Node」选项，输入要编辑的节点 ID，并指定节点的新坐标。与添加节点类似，可以手动输入坐标或使用「Publish Point」功能。点击「Confirm」按钮后，您应看到节点位置移动。若该节点有连接的边，这些边也会相应调整。编辑现有边时，选择「Edge」选项，输入要编辑的边 ID，并指定新的起始和结束节点 ID。

### 删除节点和边

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/navigation2_route_tool/assets/route_delete.gif" alt="route_delete.gif" width="800">

要删除现有节点或边，请选择 Route Tool 面板的「Remove」选项卡。若要删除节点，选择「Node」选项；若要删除边，选择「Edge」选项。然后输入要删除的图元素 ID，点击「Delete」按钮将其从路径图中移除。若删除的节点有连接的边，这些边也会被删除。您可能需要在 Rviz 中切换路径图的可见性才能看到更改生效。

### 保存路径图

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/route_server_tools/navigation2_route_tool/assets/route_save.gif" alt="route_save.gif" width="800">

准备保存路径图时，点击面板右下角的「Save」按钮。这将打开文件浏览器，以便您指定将图保存为 geojson 文件的位置。输入文件路径并点击「Save」后，您的路径图即可用于 Nav2 Route Server！
