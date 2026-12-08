# Groot - 与行为树交互

> 原文：[Groot - Interacting with Behavior Trees](https://docs.nav2.org/tutorials/docs/groot.html)  
> 所属：[General Tutorials](../index.md)

- [可视化行为树](#visualize-behavior-trees)
- [编辑行为树](#edit-behavior-trees)
- [添加自定义节点](#adding-a-custom-node)

## 可视化行为树 {#visualize-behavior-trees}

要显示类似[图 3](#groot-nav2-default-bt) 的行为树，首先启动 Groot 可执行文件。开箱即用时，Groot 只能显示 BT.CPP 默认行为树和节点，因为它不了解 Nav2 或你的其他项目。因此，必须将 Groot 指向我们的调色板，即 Nav2 / 自定义行为树节点的索引：

1. 以编辑器模式打开 Groot。此时 Groot 应如[图 1](#groot-bt-editor) 所示。
2. 通过上下文菜单或菜单栏顶部中间的导入图标，选择「Load palette from file」。
3. 打开 `/path/to/navigation2/nav2_behavior_tree/nav2_tree_nodes.xml`，导入所有用于导航的自定义行为树节点。这是 Nav2 自定义行为树节点的调色板。此时 Groot 应如[图 2](#groot-bt-editor-with-nodes) 所示。
4. 在左上角附近选择「Load tree」。
5. 浏览要可视化的树，然后选择 OK。Nav2 BT 位于 `/path/to/navigation2/nav2_bt_navigator/behavior_trees/`。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot/assets/groot_bt_editor.png" alt="groot_bt_editor.png" width="800">

**图 1** 默认编辑器视图 {#groot-bt-editor}

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot/assets/groot_with_nav2_custom_nodes.png" alt="groot_with_nav2_custom_nodes.png" width="800">

**图 2** 加载自定义节点后的编辑器（蓝色）{#groot-bt-editor-with-nodes}

若选择默认树 `navigate_w_replanning_and_recovery.xml`，Groot 编辑器应如[图 3](#groot-nav2-default-bt) 所示。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot/assets/bt_w_replanning_and_recovery.png" alt="bt_w_replanning_and_recovery.png" width="800">

**图 3** 完整 Nav2 默认行为树 {#groot-nav2-default-bt}

> **注意**
>
> 若因调色板中缺少某些节点而无法可视化树，可能需要将其添加到调色板。我们尽量保持 Nav2 BT 节点与调色板同步；若发现缺失，请提交 issue 或 pull request，我们会尽快更新。

## 编辑行为树 {#edit-behavior-trees}

在编辑器模式下于 Groot 中打开 Nav2 BT 后，可通过 GUI 轻松修改。从类似[图 3](#groot-nav2-default-bt) 的界面开始，可从侧面板拖入新节点到工作区，然后通过节点输入/输出端口之间的「拖放」操作连接节点，将新节点组装到树中。

选中某个节点后，可修改其元数据，如名称或可参数化端口的值。修改完成后，保存新配置文件，下次在机器人上使用即可。

## 添加自定义节点 {#adding-a-custom-node}

行为树中每个节点都有专门功能。有时在设计过程中创建新节点并加入调色板很有用——甚至在实现本身存在之前。这有助于设计者在更高层逻辑中抽象节点实现细节，以及希望如何与给定节点交互（如类型、端口等）。

在 Groot 中，可创建新的自定义节点并加入树，再将这些新节点导出回调色板。节点本身的实现需在 Groot 之外单独完成，详见 [Writing a New Behavior Tree Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_bt_plugin.html#writing-new-nbt-plugin)。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot/assets/groot_create_custom_node.png" alt="groot_create_custom_node.png" width="800">

**图 4** 创建新自定义节点 {#groot-create-custom-node}

在编辑器模式下，点击[图 4](#groot-create-custom-node) 中橙色标记的图标，即可开始创建新自定义节点。这将打开类似[图 5](#groot-interactive-node-creation) 的新窗口，要求填写新节点的元数据。需要填写标准信息，如名称（绿框）、节点类型（橙框），以及用于参数化或访问黑板变量的可选端口（蓝框）。

在[图 5](#groot-interactive-node-creation) 中点击 OK 后，新自定义节点应以蓝色出现在 TreeNode Palette 中，如[图 6](#groot-export-new-node) 所示。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot/assets/groot_interactive_node_creation.png" alt="groot_interactive_node_creation.png" width="800">

**图 5** 描述新节点的 UI {#groot-interactive-node-creation}

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot/assets/groot_export_new_node.png" alt="groot_export_new_node.png" width="800">

**图 6** 导出新自定义节点 {#groot-export-new-node}

在开始基于新自定义节点创建 BT 之前，建议导出新建节点以防 Groot 崩溃。可通过[图 6](#groot-export-new-node) 中绿色高亮图标完成。在[图 5](#groot-interactive-node-creation) 中创建节点的 XML 输出如下。更多示例见 [Nav2 BT 节点调色板 XML](https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/nav2_tree_nodes.xml)。

```xml
<root>
    <TreeNodesModel>
        <Action ID="MyAwesomeNewNode">
            <input_port name="key_name" default="false">coffee</input_port>
            <output_port name="key_name2" default="42">Sense of life</output_port>
            <inout_port name="next_target" default="pancakes">rolling target</inout_port>
        </Action>
    </TreeNodesModel>
</root>
```
