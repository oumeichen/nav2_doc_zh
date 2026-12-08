# 配置 Behavior Tree XML 节点（Configuring BT XML Nodes）

> 原文：[Configuring BT XML Nodes](https://docs.nav2.org/configuration/packages/configuring-bt-xml.html)  
> 所属：[Configuration Guide](../index.md)

[nav2_behavior_tree](https://github.com/ros-navigation/navigation2/tree/main/nav2_behavior_tree) 包提供了若干导航专用节点，这些节点已预注册，可包含在行为树中。

请参阅此[入门介绍](https://www.behaviortree.dev/docs/learn-the-basics/BT_basics)，了解行为树的工作原理以及 action、condition、control 与 decorator 的区别。

建议参阅 [Groot 教程](../../general-tutorials/docs/08_using_groot.md)，了解如何使用 Groot 可视化与修改行为树。

## Action 插件（Action Plugins）

- [Wait](https://docs.nav2.org/configuration/packages/bt-plugins/actions/Wait.html)
- [Spin](https://docs.nav2.org/configuration/packages/bt-plugins/actions/Spin.html)
- [BackUp](https://docs.nav2.org/configuration/packages/bt-plugins/actions/BackUp.html)
- [DriveOnHeading](https://docs.nav2.org/configuration/packages/bt-plugins/actions/DriveOnHeading.html)
- [AssistedTeleop](https://docs.nav2.org/configuration/packages/bt-plugins/actions/AssistedTeleop.html)
- [ComputePathToPose](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ComputePathToPose.html)
- [ComputeRoute](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ComputeRoute.html)
- [ComputeAndTrackRoute](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ComputeAndTrackRoute.html)
- [FollowPath](https://docs.nav2.org/configuration/packages/bt-plugins/actions/FollowPath.html)
- [NavigateToPose](https://docs.nav2.org/configuration/packages/bt-plugins/actions/NavigateToPose.html)
- [ClearEntireCostmap](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ClearEntireCostmap.html)
- [ClearCostmapExceptRegion](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ClearCostmapExceptRegion.html)
- [ClearCostmapAroundRobot](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ClearCostmapAroundRobot.html)
- [ClearCostmapAroundPose](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ClearCostmapAroundPose.html)
- [ReinitializeGlobalLocalization](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ReinitializeGlobalLocalization.html)
- [TruncatePath](https://docs.nav2.org/configuration/packages/bt-plugins/actions/TruncatePath.html)
- [TruncatePathLocal](https://docs.nav2.org/configuration/packages/bt-plugins/actions/TruncatePathLocal.html)
- [PlannerSelector](https://docs.nav2.org/configuration/packages/bt-plugins/actions/PlannerSelector.html)
- [ControllerSelector](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ControllerSelector.html)
- [SmootherSelector](https://docs.nav2.org/configuration/packages/bt-plugins/actions/SmootherSelector.html)
- [GoalCheckerSelector](https://docs.nav2.org/configuration/packages/bt-plugins/actions/GoalCheckerSelector.html)
- [ProgressCheckerSelector](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ProgressCheckerSelector.html)
- [PathHandlerSelector](https://docs.nav2.org/configuration/packages/bt-plugins/actions/PathHandlerSelector.html)
- [NavigateThroughPoses](https://docs.nav2.org/configuration/packages/bt-plugins/actions/NavigateThroughPoses.html)
- [ComputePathThroughPoses](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ComputePathThroughPoses.html)
- [ComputeCoveragePath](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ComputeCoveragePath.html)
- [CancelCoverage](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CancelCoverage.html)
- [RemovePassedGoals](https://docs.nav2.org/configuration/packages/bt-plugins/actions/RemovePassedGoals.html)
- [RemoveInCollisionGoals](https://docs.nav2.org/configuration/packages/bt-plugins/actions/RemoveInCollisionGoals.html)
- [CancelControl](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CancelControl.html)
- [CancelBackUp](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CancelBackUp.html)
- [CancelSpin](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CancelSpin.html)
- [CancelWait](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CancelWait.html)
- [CancelDriveOnHeading](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CancelDriveOnHeading.html)
- [CancelAssistedTeleop](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CancelAssistedTeleop.html)
- [CancelComputeAndTrackRoute](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CancelComputeAndTrackRoute.html)
- [SmoothPath](https://docs.nav2.org/configuration/packages/bt-plugins/actions/Smooth.html)
- [GetPoseFromPath](https://docs.nav2.org/configuration/packages/bt-plugins/actions/GetPoseFromPath.html)
- [DockRobot](https://docs.nav2.org/configuration/packages/bt-plugins/actions/DockRobot.html)
- [UndockRobot](https://docs.nav2.org/configuration/packages/bt-plugins/actions/UndockRobot.html)
- [ConcatenatePaths](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ConcatenatePaths.html)
- [GetCurrentPose](https://docs.nav2.org/configuration/packages/bt-plugins/actions/GetCurrentPose.html)
- [AppendGoalPoseToGoals](https://docs.nav2.org/configuration/packages/bt-plugins/actions/AppendGoalPoseToGoals.html)
- [ExtractRouteNodesAsGoals](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ExtractRouteNodesAsGoals.html)
- [GetNextFewGoals](https://docs.nav2.org/configuration/packages/bt-plugins/actions/GetNextFewGoals.html)
- [ToggleCollisionMonitor](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ToggleCollisionMonitor.html)
- [FollowObject](https://docs.nav2.org/configuration/packages/bt-plugins/actions/FollowObject.html)
- [CancelFollowObject](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CancelFollowObject.html)
- [ValidatePath](https://docs.nav2.org/configuration/packages/bt-plugins/actions/ValidatePath.html)
- [CheckPoseOccupancy](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CheckPoseOccupancy.html)
- [CheckStopStatus](https://docs.nav2.org/configuration/packages/bt-plugins/actions/CheckStopStatus.html)

## Condition 插件（Condition Plugins）

- [GoalReached](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/GoalReached.html)
- [TransformAvailable](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/TransformAvailable.html)
- [DistanceTraveled](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/DistanceTraveled.html)
- [GoalUpdated](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/GoalUpdated.html)
- [GlobalUpdatedGoal](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/GlobalUpdatedGoal.html)
- [InitialPoseReceived](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/InitialPoseReceived.html)
- [IsGoalNearby](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/IsGoalNearby.html)
- [IsStuck](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/IsStuck.html)
- [TimeExpired](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/TimeExpired.html)
- [IsBatteryLow](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/IsBatteryLow.html)
- [IsWithinPathTrackingBounds](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/IsWithinPathTrackingBounds.html)
- [PathExpiringTimer](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/PathExpiringTimer.html)
- [AreErrorCodesPresent](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/AreErrorCodesPresent.html)
- [WouldAControllerRecoveryHelp](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/WouldAControllerRecoveryHelp.html)
- [WouldAPlannerRecoveryHelp](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/WouldAPlannerRecoveryHelp.html)
- [WouldASmootherRecoveryHelp](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/WouldASmootherRecoveryHelp.html)
- [WouldARouteRecoveryHelp](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/WouldARouteRecoveryHelp.html)
- [IsBatteryCharging](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/IsBatteryCharging.html)
- [ArePosesNear](https://docs.nav2.org/configuration/packages/bt-plugins/conditions/ArePosesNear.html)

## Control 插件（Control Plugins）

- [PipelineSequence](https://docs.nav2.org/configuration/packages/bt-plugins/controls/PipelineSequence.html)
- [RoundRobin](https://docs.nav2.org/configuration/packages/bt-plugins/controls/RoundRobin.html)
- [RecoveryNode](https://docs.nav2.org/configuration/packages/bt-plugins/controls/RecoveryNode.html)
- [NonblockingSequence](https://docs.nav2.org/configuration/packages/bt-plugins/controls/NonblockingSequence.html)
- [PersistentSequence](https://docs.nav2.org/configuration/packages/bt-plugins/controls/PersistentSequence.html)
- [PauseResumeController](https://docs.nav2.org/configuration/packages/bt-plugins/controls/PauseResumeController.html)

## Decorator 插件（Decorator Plugins）

- [RateController](https://docs.nav2.org/configuration/packages/bt-plugins/decorators/RateController.html)
- [DistanceController](https://docs.nav2.org/configuration/packages/bt-plugins/decorators/DistanceController.html)
- [SpeedController](https://docs.nav2.org/configuration/packages/bt-plugins/decorators/SpeedController.html)
- [GoalUpdater](https://docs.nav2.org/configuration/packages/bt-plugins/decorators/GoalUpdater.html)
- [PathLongerOnApproach](https://docs.nav2.org/configuration/packages/bt-plugins/decorators/PathLongerOnApproach.html)
- [SingleTrigger](https://docs.nav2.org/configuration/packages/bt-plugins/decorators/SingleTrigger.html)
- [GoalUpdatedController](https://docs.nav2.org/configuration/packages/bt-plugins/decorators/GoalUpdatedController.html)

## 示例（Example）

该行为树以 1 Hz 周期性重规划全局路径，并包含恢复动作。

```
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <RecoveryNode number_of_retries="6" name="NavigateRecovery">
      <PipelineSequence name="NavigateWithReplanning">
        <RateController hz="1.0">
          <RecoveryNode number_of_retries="1" name="ComputePathToPose">
            <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
            <ReactiveFallback name="ComputePathToPoseRecoveryFallback">
              <GoalUpdated/>
              <ClearEntireCostmap name="ClearGlobalCostmap-Context" service_name="global_costmap/clear_entirely_global_costmap"/>
            </ReactiveFallback>
          </RecoveryNode>
        </RateController>
        <RecoveryNode number_of_retries="1" name="FollowPath">
          <FollowPath path="{path}" controller_id="FollowPath"/>
          <ReactiveFallback name="FollowPathRecoveryFallback">
            <GoalUpdated/>
            <ClearEntireCostmap name="ClearLocalCostmap-Context" service_name="local_costmap/clear_entirely_local_costmap"/>
          </ReactiveFallback>
        </RecoveryNode>
      </PipelineSequence>
      <ReactiveFallback name="RecoveryFallback">
        <GoalUpdated/>
        <RoundRobin name="RecoveryActions">
          <Sequence name="ClearingActions">
            <ClearEntireCostmap name="ClearLocalCostmap-Subtree" service_name="local_costmap/clear_entirely_local_costmap"/>
            <ClearEntireCostmap name="ClearGlobalCostmap-Subtree" service_name="global_costmap/clear_entirely_global_costmap"/>
          </Sequence>
          <Spin spin_dist="1.57"/>
          <Wait wait_duration="5"/>
          <BackUp backup_dist="0.15" backup_speed="0.025"/>
        </RoundRobin>
      </ReactiveFallback>
    </RecoveryNode>
  </BehaviorTree>
</root>

```

---

返回 [Configuration Guide](../index.md)
