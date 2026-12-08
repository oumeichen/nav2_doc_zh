# 配置 DWB Controller（Configuring DWB Controller）

> 原文：[DWB Controller](https://docs.nav2.org/configuration/packages/configuring-dwb-controller.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_dwb_controller)。

DWB controller 是默认 controller。它是 [David Lu 的 controller](https://github.com/locusrobotics/robot_navigation/tree/master/dwb_local_planner) 的分支，使用 Dynamic Window Approach 为 ROS 2 做了修改。

## Controller（Controller）

- [DWB Controller](https://docs.nav2.org/configuration/packages/dwb-params/controller.html)
- [XYTheta Iterator](https://docs.nav2.org/configuration/packages/dwb-params/iterator.html)
- [Kinematic Parameters](https://docs.nav2.org/configuration/packages/dwb-params/kinematic.html)
- [Publisher](https://docs.nav2.org/configuration/packages/dwb-params/visualization.html)

## 插件（Plugins）

以下插件位于 `dwb_plugins` 命名空间内。

- [LimitedAccelGenerator](https://docs.nav2.org/configuration/packages/dwb-plugins/limited_accel_generator.html)
- [StandardTrajectoryGenerator](https://docs.nav2.org/configuration/packages/dwb-plugins/standard_traj_generator.html)

## Trajectory Critics（Trajectory Critics）

以下 trajectory critics 位于 `dwb_critics` 命名空间内。

- [BaseObstacleCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/base_obstacle.html)
- [GoalAlignCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/goal_align.html)
- [GoalDistCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/goal_dist.html)
- [ObstacleFootprintCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/obstacle_footprint.html)
- [OscillationCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/oscillation.html)
- [PathAlignCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/path_align.html)
- [PathDistCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/path_dist.html)
- [PreferForwardCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/prefer_forward.html)
- [RotateToGoalCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/rotate_to_goal.html)
- [TwirlingCritic](https://docs.nav2.org/configuration/packages/trajectory_critics/twirling.html)

## 示例（Example）

```
controller_server:
  ros__parameters:
    # controller server parameters (see Controller Server for more info)
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    progress_checker_plugins: ["progress_checker"] # progress_checker_plugin: "progress_checker" For Humble and older
    goal_checker_plugins: ["goal_checker"]
    controller_plugins: ["FollowPath"]
    progress_checker:
      plugin: "nav2_controller::SimpleProgressChecker"
      required_movement_radius: 0.5
      movement_time_allowance: 10.0
    goal_checker:
      plugin: "nav2_controller::SimpleGoalChecker"
      xy_goal_tolerance: 0.25
      yaw_goal_tolerance: 0.25
      stateful: True
    # DWB controller parameters
    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"
      debug_trajectory_details: True
      min_vel_x: 0.0
      min_vel_y: 0.0
      max_vel_x: 0.26
      max_vel_y: 0.0
      max_vel_theta: 1.0
      min_speed_xy: 0.0
      max_speed_xy: 0.26
      min_speed_theta: 0.0
      acc_lim_x: 2.5
      acc_lim_y: 0.0
      acc_lim_theta: 3.2
      decel_lim_x: -2.5
      decel_lim_y: 0.0
      decel_lim_theta: -3.2
      vx_samples: 20
      vy_samples: 5
      vtheta_samples: 20
      sim_time: 1.7
      linear_granularity: 0.05
      angular_granularity: 0.025
      xy_goal_tolerance: 0.25
      path_length_tolerance: 1.0
      trans_stopped_velocity: 0.25
      short_circuit_trajectory_evaluation: True
      limit_vel_cmd_in_traj: False
      stateful: True
      critics: ["RotateToGoal", "Oscillation", "BaseObstacle", "GoalAlign", "PathAlign", "PathDist", "GoalDist"]
      BaseObstacle.scale: 0.02
      PathAlign.scale: 32.0
      GoalAlign.scale: 24.0
      PathAlign.forward_point_distance: 0.1
      GoalAlign.forward_point_distance: 0.1
      PathDist.scale: 32.0
      GoalDist.scale: 24.0
      RotateToGoal.scale: 32.0
      RotateToGoal.slowing_factor: 5.0
      RotateToGoal.lookahead_time: -1.0

```
