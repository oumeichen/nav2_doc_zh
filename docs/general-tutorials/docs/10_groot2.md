# Groot2 - 与行为树交互

> 原文：[Groot2 - Interacting with Behavior Trees](https://docs.nav2.org/tutorials/docs/groot2.html)  
> 所属：[General Tutorials](../index.md)

- [可视化行为树](#visualize-behavior-trees)
- [编辑行为树](#edit-behavior-trees)
- [添加自定义节点](#adding-a-custom-node)

## 可视化行为树 {#visualize-behavior-trees}

要显示默认编辑器视图，首先启动 Groot2 可执行文件。开箱即用时，Groot2 只能显示 BT.CPP 默认行为树和节点，因为它不了解 Nav2 或你的其他项目。因此，必须将 Groot2 指向我们的调色板，即 Nav2 / 自定义行为树节点的索引：

1. 以编辑器模式打开 Groot2。界面应如下方第一张图所示。
2. 点击下方第二张图中红色图标，打开 `/path/to/navigation2/nav2_behavior_tree/nav2_tree_nodes.xml`，导入所有用于导航的自定义行为树节点。加载完成后，应能看到 Nav2 完整自定义节点调色板。
3. 点击下方第二张图中蓝色图标，浏览要可视化的树，然后选择 Open。Nav2 BT 位于 `/path/to/navigation2/nav2_bt_navigator/behavior_trees/`。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/groot_bt_editor.png" alt="groot_bt_editor1.png" width="800">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/groot_with_nav2_custom_nodes.png" alt="groot_with_nav2_custom_nodes1.png" width="800">

若选择默认树 `navigate_w_replanning_and_recovery.xml`，Groot2 编辑器应显示完整行为树结构，如下方图片所示。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/bt_w_replanning_and_recovery.png" alt="bt_w_replanning_and_recovery1.png" width="800">

还可在偏好设置中勾选/取消勾选 Nodes 可视化部分，以便更好地查看树结构。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/groot_preferences.png" alt="groot_preferences.png" width="800">

> **注意**
>
> 若因调色板中缺少某些节点而无法可视化树，可能需要将其添加到调色板。我们尽量保持 Nav2 BT 节点与调色板同步；若发现缺失，请提交 issue 或 pull request，我们会尽快更新。

## 编辑行为树 {#edit-behavior-trees}

在编辑器模式下于 Groot2 中打开 Nav2 BT 后，可通过 GUI 轻松修改。可从侧面板拖入新节点到工作区，然后通过节点输入/输出端口之间的「拖放」操作连接节点，将新节点组装到树中。

选中某个节点后，可修改其元数据，如名称或可参数化端口的值。修改完成后，保存新配置文件，下次在机器人上使用即可。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/editing_bt.png" alt="editing_bt.png" width="800">

## 添加自定义节点 {#adding-a-custom-node}

行为树中每个节点都有专门功能。有时在设计过程中创建新节点并加入调色板很有用——甚至在实现本身存在之前。这有助于设计者在更高层逻辑中抽象节点实现细节，以及希望如何与给定节点交互（如类型、端口等）。

在 Groot2 中，可创建新的自定义节点并加入树，再将这些新节点导出回调色板。节点本身的实现需在 Groot2 之外单独完成，详见 [Writing a New Behavior Tree Plugin](https://docs.nav2.org/plugin_tutorials/docs/writing_new_bt_plugin.html#writing-new-nbt-plugin)。

在编辑器模式下，点击红色标记图标，即可开始创建新自定义节点。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/groot_create_custom_node.png" alt="groot_create_custom_node1.png" width="800">

这将打开如下新窗口。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/groot_interactive_node_creation.png" alt="groot_interactive_node_creation1.png" width="800">

在该窗口中，需要填写新节点的元数据。需要填写标准信息，如端口名称、节点类型，以及用于参数化或访问黑板变量的可选端口。完成后点击 OK，新自定义节点应出现在 TreeNode Palette 中。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/groot_new_node.png" alt="groot_new_node.png" width="800">

## 导出行为树 {#exporting-behavior-trees}

在 Groot2 中完成行为树的编辑或创建后，可将其导出供应用使用。可使用下方图片中的 Export Project 按钮，或使用旁边的 Save Current Project As 按钮。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/groot_export_button.png" alt="groot_export_button.png" width="800">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/assets/groot_export_page.png" alt="groot_export_page.png" width="800">

行为树已成功导出！下次打开 Groot2 时可重新加载。
