# Groot 教程

> 原文：[Groot Tutorials](https://docs.nav2.org/tutorials/docs/using_groot.html)  
> 所属：[General Tutorials](../index.md)

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot/assets/groot_start_menu.png" alt="groot_start_menu.png" width="800">

## 概述

[▶ 观看视频](https://www.youtube.com/watch?v=Z6xCat0zaWU)

[Groot](https://github.com/BehaviorTree/Groot) 是 [BehaviorTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP) 库的配套应用，用于创建、编辑和可视化行为树。行为树与 Nav2 深度集成，是编排复杂导航与自主任务栈中各任务服务器逻辑的主要方式。

行为树（Behavior Tree，简称 BT）由许多执行不同任务的节点组成，并控制逻辑流程，类似于分层或有限状态机，但以树形结构组织。这些节点类型包括 Action、Condition、Control 或 Decorator，详见 [Navigation Concepts](https://docs.nav2.org/concepts/index.html#concepts) 与 [BehaviorTree.CPP 节点类型](https://www.behaviortree.dev/docs/learn-the-basics/BT_basics#types-of-nodes)。

[Writing a New Behavior Tree Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_bt_plugin.html#writing-new-nbt-plugin) 提供了创建简单 `Action` 节点的优秀示例。本教程仅关注启动 Groot、可视化行为树，以及针对特定需求修改该树（假设已有 BT 节点库）。幸运的是，Nav2 开箱即用提供了大量 BT 节点，详见 [Navigation Plugins](https://docs.nav2.org/plugins/index.html#plugins)。

BehaviorTree.CPP 中的 BT 配置文件是 XML 文件，用于在运行时从相应库中动态加载 BT 节点插件，并将其映射到名称。XML 格式详见[此处](https://www.behaviortree.dev/docs/learn-the-basics/xml_format/)。因此，Groot 需要一份可访问的节点列表及其重要元数据（如类型和端口/参数）。本教程后续将其称为节点「调色板」（palette）。

上方视频中，Groot 与 RViz 以及 SIEMENS 提供的 100% 配备 ROS 硬件的测试平台并排展示。

Groot 与 Groot2 均有教程可用，Groot2 为较新版本。Groot 配合 BehaviorTree.CPP v3.x 使用，Groot2 面向 v4.x 设计。

## 目录

- [Groot - 与行为树交互](09_groot.md)
- [Groot2 - 与行为树交互](10_groot2.md)
