# 配置 Behavior-Tree Navigator（Configuring BT Navigator）

> 原文：[Configuring BT Navigator](https://docs.nav2.org/configuration/packages/configuring-bt-navigator.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_bt_navigator)。

BT Navigator（Behavior Tree Navigator）模块实现了 NavigateToPose、NavigateThroughPoses 等任务接口。它是基于行为树的导航实现，旨在为导航任务提供灵活性，并便于指定包含恢复动作的复杂机器人行为。

建议参阅 [Groot 教程](../../general-tutorials/docs/08_using_groot.md)，了解如何使用 Groot 可视化与修改行为树。

请确保查阅本页未讨论的非默认 navigator 插件的所有参数（例如 `CoverageNavigator` 或自定义插件）。

## 参数（Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `navigators` | vector\<string\> | {'navigate_to_pose', 'navigate_through_poses'} | Iron 新增：实现 `nav2_core::BehaviorTreeNavigator` 接口的 navigator 类型插件。它们实现带有自定义接口定义的 action server，并使用这些数据填充与处理行为树导航请求。插件类定义在同一命名空间下，见下方示例。默认值对应 `NavigateToPoseNavigator` 与 `NavigateThroughPosesNavigator`。 |
| `default_nav_to_pose_bt_xml` | string | N/A | `NavigateToPose` 的默认行为树 XML 描述文件路径，详见 [Behavior Tree XML Nodes](03_configuring-bt-xml.md)。Galactic 之前该参数名为 `default_bt_xml_filename`。可使用替换语法指定文件路径，如 `$(find-pkg-share my_package)/behavior_tree/my_nav_to_pose_bt.xml`。若留空，将从 `nav2_bt_navigator` 包加载默认行为树 XML。 |
| `default_nav_through_poses_bt_xml` | string | N/A | `NavigateThroughPoses` 的默认行为树 XML 描述文件路径，详见 [Behavior Tree XML Nodes](03_configuring-bt-xml.md)。Galactic 在加入 `NavigateThroughPoses` 后新增。可使用替换语法指定文件路径，如 `$(find-pkg-share my_package)/behavior_tree/my_nav_through_poses_bt.xml`。若留空，将从 `nav2_bt_navigator` 包加载默认行为树 XML。 |
| `always_reload_bt_xml` | bool | false | 始终加载请求的行为树 XML 描述，无论当前活动的 XML 名称如何。 |
| `bt_log_idle_transitions` | bool | true | 是否将行为树中的 idle（无状态变化）转换记录到 `/behavior_tree_log` 话题与控制台输出。为 `false` 时仅记录状态变化，减少话题与控制台噪声。为 `true`（默认）时发布所有 tick 转换，包括 idle 转换。 |
| `plugin_lib_names` | vector\<string\> | [""] | 行为树节点共享库列表。所有 Nav2 BT 库会自动包含，因此此处只需包含你的新自定义插件（Jazzy 新增）。 |
| `bt_loop_duration` | int | 10 | 每次 BT 执行迭代的持续时间（毫秒）。 |
| `filter_duration` | double | 0.3 | 对机器人速度进行平滑的持续时间（秒）。 |
| `default_server_timeout` | int | 20 | BT action 节点等待 action server 确认的默认超时（毫秒）。若 BT 节点提供了输入端口 "server_timeout"，该值将被覆盖。 |
| `default_cancel_timeout` | int | 50 | 节点 halt 期间 BT action 节点取消请求的默认超时（毫秒）。若 BT 节点提供了输入端口 "cancel_timeout"，该值将被覆盖。 |
| `wait_for_service_timeout` | int | 1000 | Action 或 Service BT 节点在 BT 初始化时等待 service 或 action server 确认的默认超时（毫秒）（例如 `wait_for_action_server(timeout)`）。若 BT 节点提供了输入端口 "wait_for_service_timeout"，该值将被覆盖。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `transform_tolerance` | double | 0.1 | TF 变换容差（秒）。 |
| `global_frame` | string | map | 参考坐标系。 |
| `robot_base_frame` | string | base_link | 机器人基座坐标系。 |
| `odom_topic` | string | odom | 发布里程计数据的话题。 |
| `error_code_name_prefixes` | vector\<string\> | ["assisted_teleop", "backup", "compute_path", "dock_robot", "drive_on_heading", "follow_path", "nav_thru_poses", "nav_to_pose", "spin", "route", "undock_robot", "wait"] | Kilted 及更新版本：错误码名称前缀列表，将附加 '_error_code' 与 '_error_msg' 并在 navigator 中止错误处理时搜索。 |
| `error_code_names` | vector\<string\> | ["compute_path_error_code", "follow_path_error_code"] | Jazzy 及更早版本：用于比较的错误码列表。 |
| `bond_heartbeat_period` | double | 0.25 | lifecycle node bond 机制的发布周期（/bond 话题）。若小于等于 0.0 则禁用。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |
| `bt_search_directories` | vector\<string\> | $(find-pkg-share nav2_bt_navigator)/behavior_trees | 存放行为树 XML 文件的目录列表。用于注册所有行为树与子树。 |
| `allow_navigator_preemption` | bool | false | 控制新的导航目标是否可抢占当前活动的 navigator。为 false 时，若 navigator 已在运行且收到针对不同 navigator 的新目标，则拒绝新目标。为 true 时，新目标通知活动 navigator 停止，等待其结束，然后将控制权交给新 navigator。 |
| `navigator_preemption_timeout` | int | 500 | 仅当 `allow_navigator_preemption` 为 true 时相关。设置等待当前活动 navigator 停止的最长时间（毫秒）。若活动 navigator 未在此超时内结束，则拒绝新目标。 |

## NavigateToPose 参数（NavigateToPose Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `<navigate_to_pose_name>.goal_blackboard_id` | string | "goal" | 用于向行为树提供 `NavigateToPose` 目标的 blackboard 变量。应与 BT XML 文件的端口匹配。 |
| `<navigate_to_pose_name>.path_blackboard_id` | string | "path" | 用于从行为树获取 `NavigateToPose` feedback 路径的 blackboard 变量。应与 BT XML 文件的端口名称匹配。 |
| `<navigate_to_pose_name>.tracking_feedback_blackboard_id` | string | "tracking_feedback" | 用于从行为树获取 `NavigateToPose` feedback 跟踪反馈的 blackboard 变量。应与 BT XML 文件的端口名称匹配。 |
| `<navigate_to_pose_name>.enable_groot_monitoring` | bool | False | 是否为该 navigator 启用 Groot2 监控。 |
| `<navigate_to_pose_name>.groot_server_port` | int | 1667 | Groot2 服务器端口号。 |
| `<navigate_to_pose_name>.search_window` | double | 2.0 | 搜索算法沿路径查找最近点的距离（米）。 |

> **注意**
>
> 在 Groot2 中，只需指定 server port 值，无需指定 publisher port，因为 publisher port 始终为 server port + 1。因此，若要使用另一个 navigator，下一个可用端口为 1669。

## NavigateThroughPoses 参数（NavigateThroughPoses Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `<navigate_through_poses>.goals_blackboard_id` | string | "goals" | 用于向行为树提供 `NavigateThroughPoses` 目标列表的 blackboard 变量。应与 BT XML 文件的端口匹配。 |
| `<navigate_through_poses>.path_blackboard_id` | string | "path" | 用于从行为树获取 `NavigateThroughPoses` feedback 路径的 blackboard 变量。应与 BT XML 文件的端口名称匹配。 |
| `<navigate_through_poses>.tracking_feedback_blackboard_id` | string | "tracking_feedback" | 用于从行为树获取 `NavigateThroughPoses` feedback 跟踪反馈的 blackboard 变量。应与 BT XML 文件的端口名称匹配。 |
| `<navigate_through_poses>.waypoint_statuses_blackboard_id` | string | "waypoint_statuses" | 用于从行为树获取 `NavigateThroughPoses` feedback/result 中 waypoint 状态的 blackboard 变量。应与 BT XML 文件的端口匹配。 |
| `<navigate_through_poses>.enable_groot_monitoring` | bool | False | 是否为该 navigator 启用 Groot2 监控。 |
| `<navigate_through_poses>.groot_server_port` | int | 1669 | Groot2 服务器端口号。 |
| `<navigate_through_poses>.search_window` | double | 2.0 | 搜索算法沿路径查找最近点的距离（米）。 |

> **注意**
>
> 在 Groot2 中，只需指定 server port 值，无需指定 publisher port，因为 publisher port 始终为 server port + 1。因此，若要使用另一个 navigator，下一个可用端口为 1671。

## 示例（Example）

```
bt_navigator:
  ros__parameters:
    global_frame: map
    robot_base_frame: base_link
    transform_tolerance: 0.1
    filter_duration: 0.3
    default_server_timeout: 20
    default_cancel_timeout: 50
    introspection_mode: "disabled"
    default_nav_to_pose_bt_xml: replace/with/path/to/bt.xml # or $(find-pkg-share my_package)/behavior_tree/my_nav_to_pose_bt.xml
    default_nav_through_poses_bt_xml: replace/with/path/to/bt.xml # or $(find-pkg-share my_package)/behavior_tree/my_nav_through_poses_bt.xml
    always_reload_bt_xml: false
    bt_log_idle_transitions: true
    goal_blackboard_id: goal
    goals_blackboard_id: goals
    path_blackboard_id: path
    waypoint_statuses_blackboard_id: waypoint_statuses
    navigators: ['navigate_to_pose', 'navigate_through_poses']
    bt_search_directories:
      - $(find-pkg-share nav2_bt_navigator)/behavior_trees
    navigate_to_pose:
      plugin: "nav2_bt_navigator::NavigateToPoseNavigator" # In Iron and older versions, "/" was used instead of "::"
      enable_groot_monitoring: false
      groot_server_port: 1667
      search_window: 2.0
    navigate_through_poses:
      plugin: "nav2_bt_navigator::NavigateThroughPosesNavigator" # In Iron and older versions, "/" was used instead of "::"
      enable_groot_monitoring: false
      groot_server_port: 1669
      search_window: 2.0
    plugin_lib_names:
      - nav2_compute_path_to_pose_action_bt_node
      - nav2_follow_path_action_bt_node
      - nav2_back_up_action_bt_node
      - nav2_spin_action_bt_node
      - nav2_wait_action_bt_node
      - nav2_clear_costmap_service_bt_node
      - nav2_is_stuck_condition_bt_node
      - nav2_is_stopped_condition_bt_node
      - nav2_goal_reached_condition_bt_node
      - nav2_initial_pose_received_condition_bt_node
      - nav2_goal_updated_condition_bt_node
      - nav2_reinitialize_global_localization_service_bt_node
      - nav2_rate_controller_bt_node
      - nav2_distance_controller_bt_node
      - nav2_speed_controller_bt_node
      - nav2_recovery_node_bt_node
      - nav2_pipeline_sequence_bt_node
      - nav2_persistent_sequence_bt_node
      - nav2_pause_resume_controller_bt_node
      - nav2_round_robin_node_bt_node
      - nav2_transform_available_condition_bt_node
      - nav2_time_expired_condition_bt_node
      - nav2_distance_traveled_condition_bt_node
      - nav2_single_trigger_bt_node
    error_code_name_prefixes:
      - assisted_teleop
      - backup
      - compute_path
      - dock_robot
      - drive_on_heading
      - follow_path
      - nav_thru_poses
      - nav_to_pose
      - spin
      - route
      - undock_robot
      - wait

```

---

返回 [Configuration Guide](../index.md)
