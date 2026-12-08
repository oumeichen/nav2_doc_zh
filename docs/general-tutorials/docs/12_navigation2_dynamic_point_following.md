# 动态目标跟随

> 原文：[Dynamic Object Following](https://docs.nav2.org/tutorials/docs/navigation2_dynamic_point_following.html)  
> 所属：[General Tutorials](../index.md)

Nav2 为动态目标跟随任务提供两种不同方法：

- **Following Server**：专用服务器，处理动态目标跟随，内置恢复机制和平滑控制。
- **ComputePathToPose 和 FollowPath**：基于行为树的方法，使用传统导航组件实现自定义跟随行为。

## 使用 Following Server {#using-following-server}

- [Following Server 概述](#following-server-overview)
- [Following Server 教程步骤](#following-server-tutorial-steps)

### Following Server 概述 {#following-server-overview}

Following server 是 Nav2 中的专用服务器，用于处理动态目标跟随任务。它动态跟随目标，同时保持 `desired_distance` 参数定义的指定距离。该服务器抽象了跟踪和跟随移动目标的复杂性，使用户可专注于更高层导航目标。

`FollowObject` action 可通过两种不同输入方式调用：

- `pose_topic`：发布要跟随目标位姿的话题。使用此方法时，服务器订阅指定话题，类型为 `geometry_msgs::msg::PoseStamped`，包含要跟随目标的位姿。
- `tracked_frame`：要跟随的目标 TF 帧。使用此方法时，服务器直接通过 transform 树跟随指定帧名。

Following server 使用与 Docking server 相同的控制器，利用 `SmoothControlLaw` 生成速度命令以平滑跟随目标。这确保 Nav2 专用服务器间一致且可预测的运动行为。

**恢复机制**：若目标在一段时间内无法检测（如位姿话题停止发布），服务器实现恢复机制，机器人将左右旋转搜索，直到重新定位目标。

### Following Server 教程步骤 {#following-server-tutorial-steps}

要使用 Following server，需在行为树中配置它。这涉及设置必要的 action 节点和参数以确保平滑跟随行为。`FollowObject` action 节点提供两种目标跟踪方法。

#### 方法 1：使用 pose_topic {#method-1-using-pose-topic}

使用位姿话题跟随动态目标的最简行为树如下：

```
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <FollowObject name="FollowPerson" pose_topic="/person_pose" max_duration="0.0"/>
  </BehaviorTree>
</root>

```

在此配置中：

- `pose_topic`：指定发布 `geometry_msgs::msg::PoseStamped` 消息（含目标位姿）的话题（`/person_pose`）
- `max_duration`：action 运行时长（0.0 表示无限）

#### 方法 2：使用 tracked_frame {#method-2-using-tracked-frame}

也可直接跟随特定 TF 帧：

```
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <FollowObject name="FollowPerson" tracked_frame="person_frame" max_duration="0.0"/>
  </BehaviorTree>
</root>

```

在此配置中：

- `tracked_frame`：指定通过 transform 树跟随的帧名（`person_frame`）
- `max_duration`：action 运行时长（0.0 表示无限）

**附加参数**

`FollowObject` action 支持以下附加参数用于微调：

- `desired_distance`：与目标保持的距离（米）
- `detection_timeout`：未检测到目标后触发恢复行为前的等待时间
- `rotate_to_object_timeout`：旋转恢复机制查找目标的最大允许时间
- `static_object_timeout`：判断目标是否静止的时间阈值
- `search_by_rotating`：目标丢失时启用/禁用旋转搜索恢复机制

目标无法检测时自动激活恢复行为，使用上述搜索参数。

**Following Server 实际演示**

以下视频演示 Following Server 在真实场景中的功能：

[▶ 观看视频](https://www.youtube.com/watch?v=g-g58J1g9Ww)

## 使用 ComputePathToPose 和 FollowPath {#using-computepathtopose-and-followpath}

- [ComputePathToPose 概述](#computepathtopose-overview)
- [ComputePathToPose 教程步骤](#computepathtopose-tutorial-steps)

[▶ 观看视频](https://www.youtube.com/watch?v=sRodzrrJChA)

### ComputePathToPose 概述 {#computepathtopose-overview}

本教程展示如何将 Nav2 用于 A 点到 B 点以外的任务。此处我们将使用 Nav2 无限期地以一定距离跟随移动目标。

此任务适用于跟随人或另一机器人等场景。以下是一些应用示例视频。「Carry My Luggage」RoboCup @ Home 测试，[CATIE Robotics](https://robotics.catie.fr/) 团队成功完成测试，以及一个真实（未来）世界应用：

[▶ 观看视频](https://www.youtube.com/watch?v=lTjKO4M7yZc)

[▶ 观看视频](https://www.youtube.com/watch?v=KgRKyzsja9Q)

此任务要求如下：

- 更改限于用于导航的行为树。可在需要时在 `NavigateToPose` action 中选择该行为树，或设为默认行为树。它由运行时可配置插件组成。
- 不修改 planner 和 controller 的配置。
- action 将无限运行，直到发起者取消。

检测要跟随的动态目标（如人）超出本教程范围。如下方图所示，应用应提供感兴趣目标的检测器，向 `NavigateToPose` action 发送初始位姿，并在任务期间通过话题持续更新。你可利用多种检测器：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_dynamic_point_following/assets/main_diagram.png" alt="main_diagram.png" width="800">

### ComputePathToPose 教程步骤 {#computepathtopose-tutorial-steps}

#### 0 - 创建行为树 {#create-the-behavior-tree}

从以下简单行为树开始。该行为树以 1 Hz 重新规划新路径，并将路径传给 controller 跟随：

```
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <PipelineSequence name="NavigateWithReplanning">
      <RateController hz="1.0">
        <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
      </RateController>
      <FollowPath path="{path}" controller_id="FollowPath"/>
    </PipelineSequence>
  </BehaviorTree>
</root>

```

首先，让该行为运行直到失败。为此使用 `KeepRunningUntilFailure` 控制节点。

```
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <PipelineSequence name="NavigateWithReplanning">
      <RateController hz="1.0">
        <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
      </RateController>
      <KeepRunningUntilFailure>
        <FollowPath path="{path}" controller_id="FollowPath"/>
      </KeepRunningUntilFailure>
    </PipelineSequence>
  </BehaviorTree>
</root>

```

然后使用 decorator `GoalUpdater` 接受要跟随的动态目标位姿更新。该节点以当前 goal 为输入，订阅话题 `/goal_update`。若在该话题收到新 goal，则将其设为 `updated_goal`。

```
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <PipelineSequence name="NavigateWithReplanning">
      <RateController hz="1.0">
        <GoalUpdater input_goal="{goal}" output_goal="{updated_goal}">
          <ComputePathToPose goal="{updated_goal}" path="{path}" planner_id="GridBased"/>
        </GoalUpdater>
      </RateController>
      <KeepRunningUntilFailure>
        <FollowPath path="{path}" controller_id="FollowPath"/>
      </KeepRunningUntilFailure>
    </PipelineSequence>
  </BehaviorTree>
</root>

```

为保持与目标的特定距离，使用 action 节点 `TruncatePath`。该节点缩短路径，避免导航进入感兴趣目标。可通过输入端口 `distance` 设置期望距离。

```
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <PipelineSequence name="NavigateWithReplanning">
      <RateController hz="1.0">
        <Sequence>
          <GoalUpdater input_goal="{goal}" output_goal="{updated_goal}">
            <ComputePathToPose goal="{updated_goal}" path="{path}" planner_id="GridBased"/>
          </GoalUpdater>
         <TruncatePath distance="1.0" input_path="{path}" output_path="{truncated_path}"/>
        </Sequence>
      </RateController>
      <KeepRunningUntilFailure>
        <FollowPath path="{truncated_path}" controller_id="FollowPath"/>
      </KeepRunningUntilFailure>
    </PipelineSequence>
  </BehaviorTree>
</root>

```

现在可保存此行为树并用于导航任务。

参考：`nav2_bt_navigator` 包中 [已提供](https://github.com/ros-navigation/navigation2/blob/main/nav2_bt_navigator/behavior_trees/follow_point.xml) 此精确行为树。

#### 1 - 设置 Rviz 点击点 {#setup-rviz-clicked-point}

我们将使用 RViz 而非完整应用，以便在家测试而无需检测器。使用工具栏的「clicked point」按钮替代目标检测，向 Nav2 提供 goal 更新。该按钮允许在话题 `/clicked_point` 发布坐标。此点需通过程序 `clicked_point_to_pose`（来自 [此仓库](https://github.com/fmrico/nav2_test_utils)）发送到行为树。在工作空间 clone 该仓库，build，然后在终端输入：

`ros2 run nav2_test_utils clicked_point_to_pose`

可选地，可在 rviz 配置文件中将此话题 remap 为 `goal_updates`。

#### 2 - 在 Nav2 仿真中运行动态目标跟随 {#run-dynamic-object-following-in-nav2-simulation}

在一个终端启动 Nav2：

`ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False`

打开 RViz，初始化机器人位姿后，命令机器人导航到任意位置。使用 clicked point 按钮模拟感兴趣目标的新检测，如本教程顶部视频所示。

当以更高频率（1 Hz、10 Hz、100 Hz）检测障碍时，机器人跟随检测目标会更加 reactive！

[▶ 观看视频](https://www.youtube.com/watch?v=r4fIkcktZUM)
