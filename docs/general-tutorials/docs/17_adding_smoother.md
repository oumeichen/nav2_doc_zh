# 在行为树中添加 Smoother

> 原文：[Adding a Smoother to a BT](https://docs.nav2.org/tutorials/docs/adding_smoother.html)  
> 所属：[General Tutorials](../index.md)

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/adding_smoother/assets/smoothing_path.png" alt="smoothing_path.png" width="800">

## 概述

本教程说明如何向行为树添加 smoother，以平滑路径规划器输出的路径。在开始本教程之前，强烈建议先完成 [Getting Started](https://docs.nav2.org/getting_started/index.html#getting-started)，尤其是若你刚接触 ROS 与 Nav2。

## 要求

你必须已安装 Nav2 与 Turtlebot3。若尚未安装，请遵循 [Getting Started](https://docs.nav2.org/getting_started/index.html#getting-started)。你还需有一个可用的行为树（例如 Nav2 BT Navigator 包提供的），以便编辑。此外，应准备一份系统的 `nav2_params.yaml` 副本供修改。

## 教程步骤

### 0 - 熟悉 Smoother BT 节点

[SmoothPath](https://docs.nav2.org/configuration/packages/bt-plugins/actions/Smooth.html#bt-smooth-action) BT 节点是与 smoother 任务服务器交互的行为树节点，用法与 planner 或 controller 服务器类似。它包含调用该服务器的 action client，并通过 BT 端口定义参数与返回类型。它同样通过 action 接口调用服务器，该接口也可由其他服务器及 client 库单独使用。

请阅读该 BT 节点的配置页面以熟悉全部细节；核心端口包括 `unsmoothed_path` 输入端口与 `smoothed_path` 输出端口。前者接收规划算法生成的原始路径，后者在平滑后设置输出路径的值。另有其他端口，完整实现 Smoother Server 的 action API。

### 1 - 指定 Smoother 插件

要在 BT 节点中使用 smoother，须先在 smoother 服务器中配置所需的 smoother 插件。这些插件实现你要使用的具体算法。

对每个要使用的 smoother 插件，须为其指定名称（例如 `simple_smoother`、`curvature_smoother`）。该名称即其 `smoother_id`，供其他服务器通过 Smoother Server 的 action 接口请求该算法。

在每个名称下，须指定该算法的参数以及 `plugin` 名称，以便 pluginlib 加载对应算法库。下面是在机器人 `nav2_params.yaml` 中配置 2 个 smoother 插件的示例：

```
smoother_server:
  ros__parameters:
    costmap_topic: global_costmap/costmap_raw
    footprint_topic: global_costmap/published_footprint
    robot_base_frame: base_link
    transform_tolerance: 0.1
    smoother_plugins: ["simple_smoother", "curvature_smoother"]
    simple_smoother:
      plugin: "nav2_smoother::SimpleSmoother"
      tolerance: 1.0e-10
      do_refinement: True
    curvature_smoother:
      plugin: "nav2_smoother::SavitzkyGolaySmoother"

```

### 2 - 修改 BT XML

在 smoother 服务器中选定并配置好插件后，即可在导航行为的行为树中使用这些 smoother。虽然 BT 中可有多处用法，下面展示的是最常见的情形（平滑路径规划器返回的路径，并用平滑后的路径进行路径跟踪）。

> **注意**  
> 若只使用一种 smoothing 算法，则无需在 BT XML 中指定 `smoother_id`。由于只有一种选择，任何未明确请求 smoother 插件的请求都会使用该插件。若使用多种 smoother 插件，则必须填写 `smoother_id` XML 端口。

行为树中通常会有如下一行：

```
<ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased" error_code_id="{compute_path_error_code}" error_msg="{compute_path_error_msg}"/>

```

该行调用 planner 服务器，并将路径写入行为树的 `path` 黑板变量。我们将用以下内容替换该行：先计算路径，再平滑路径，最后用新的平滑路径替换 `path` 黑板变量，供系统后续使用：

```
<Sequence name="ComputeAndSmoothPath">
  <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased" error_code_id="{compute_path_error_code}" error_msg="{compute_path_error_msg}"/>
  <SmoothPath unsmoothed_path="{path}" smoothed_path="{path}" error_code_id="{smoother_error_code}" error_msg="{smoother_error_msg}"/>
</Sequence>

```

> **提示**  
> 在 `PipelineSequence` 节点内使用该序列时，建议将平滑后的路径映射到不同的黑板变量（例如 `smoothed_path="{smoothed_path}"`）。  
> 原因是 `PipelineSequence` 在任一子节点返回 `RUNNING` 时会重新 tick 所有先前的子节点。若 `FollowPath` 返回 `RUNNING`，`PipelineSequence` 会重新 tick `ComputePathToPose`，从而可能覆盖 `FollowPath` 正在使用的 `path` 变量。

若希望为 smoother 错误码配置恢复行为，例如触发行为树的系统恢复分支：

```
<Sequence name= "TryToResolveSmootherErrorCodes">
  <WouldASmootherRecoveryHelp error_code="{smoother_error_code}" error_msg="{smoother_error_msg}">
  <!-- recovery to resolve smoother error code goes here -->
<Sequence/>

```

就这么简单！你现在可以在系统中编译或使用该行为树，计划会被平滑，控制器将跟踪平滑后的路径。教程顶部的图像展示了 NavFn 的未平滑路径（红色）与平滑路径（黑色）。注意 smoother 在接近目标、转弯以及直线段过渡处的表现。若使用 contextual error codes，请记得在 BT Navigator 配置中添加 smoother 错误码前缀。

若希望看到差异但不跟踪平滑路径，可去掉 `smoothed_path="{path}"` 部分：这样会计算平滑路径，但不会用其替换原始路径。此时 `/smoothed_path` 话题由 smoother 服务器发布，供可视化或系统其他部分使用。也可将平滑路径映射到其他黑板变量，以便在行为树其他部分使用（例如 `smoothed_path="{smoothed_path}"`）。
