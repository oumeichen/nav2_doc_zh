# Simple Commander API（简易指挥官 API）

> 原文：[commander_api/index.html](https://docs.nav2.org/commander_api/index.html)

## Overview（概述）

Nav2 Simple（Python3）Commander 的目标是为 Python3 用户提供「导航即库（navigation as a library）」的能力。该 API 会替你处理所有 ROS 2 与 Action Server 相关事务，使你能专注于构建应用并利用 Nav2 的能力（前提是你已按喜好用所选插件配置好 Nav2）。我们也在 [`nav2_simple_commander`](https://github.com/ros-navigation/navigation2/tree/main/nav2_simple_commander) 包中提供了 API 用法的演示与示例，用于构建自主移动机器人中常见的基础能力。

下方给出一个简单演示。注意：`goToPose()`、`goThroughPoses()`、`followWaypoints()` 以及类似接口是**非阻塞**的，因此你可以在单线程应用中接收并处理反馈。等待任务完成时，需要使用 `while not nav.isTaskComplete()` 这种设计来轮询导航完成状态；若尚未完成，则可执行你应用关心的工作（例如处理反馈、处理机器人采集的数据，或检查故障）。

你可以用同类命令抢占（preempt）当前命令（例如用另一个 `goToPose()` 抢占正在进行的 `goToPose()`）；但若在 `goToPose()`、`goThroughPoses()` 或 `followWaypoints()` 之间切换，则必须先显式取消当前命令，再下发新命令。

```python
from nav2_simple_commander.robot_navigator import BasicNavigator, TaskResult
import rclpy

rclpy.init()
nav = BasicNavigator()

# ...

nav.setInitialPose(init_pose)
nav.waitUntilNav2Active()  # if autostarted, else use lifecycleStartup()

# ...

path = nav.getPath(init_pose, goal_pose)
smoothed_path = nav.smoothPath(path)

# ...

nav.goToPose(goal_pose)
while not nav.isTaskComplete():
  feedback = nav.getFeedback()
  if feedback.navigation_duration > 600:
    nav.cancelTask()

# ...

result = nav.getResult()
if result == TaskResult.SUCCEEDED:
    print('Goal succeeded!')
elif result == TaskResult.CANCELED:
    print('Goal was canceled!')
elif result == TaskResult.FAILED:
    print('Goal failed!')
```

## Commander API

`BasicNavigator` 提供的方法如下（含输入与预期返回）。若服务器失败，可能抛出异常或返回 `None`，请务必用 try/catch 包裹导航调用，并检查返回值是否为 `None`。

自 2023 年 9 月起：simple navigator 构造函数接受 `namespace` 字段，以支持多机器人应用或带命名空间的 Nav2 启动。

| Robot Navigator Method | Description |
| --- | --- |
| `setInitialPose(initial_pose)` | 将机器人初始位姿（`PoseStamped`）设置给定位系统 |
| `goThroughPoses(poses, behavior_tree='')` | 请求机器人途经一组位姿（`PoseStamped` 列表）行驶 |
| `goToPose(pose, behavior_tree='')` | 请求机器人行驶到某个位姿（`PoseStamped`） |
| `followWaypoints(poses)` | 请求机器人跟随一组航点（`PoseStamped` 列表）；会在每个位姿执行所选 `TaskExecutor` 插件 |
| `followPath(path, controller_id='', goal_checker_id='', progress_checker_id='', path_handler_id='')` | 请求机器人跟随一条路径（`nav_msgs/Path`，从起点到终点 `PoseStamped`） |
| `spin(spin_dist=1.57, time_allowance=10, disable_collision_checks=False)` | 请求机器人按给定角度原地旋转 |
| `driveOnHeading(dist=0.15, speed=0.025, time_allowance=10, disable_collision_checks=False)` | 请求机器人沿当前朝向行驶给定距离 |
| `backup(backup_dist=0.15, backup_speed=0.025, time_allowance=10, disable_collision_checks=False)` | 请求机器人后退给定距离 |
| `assistedTeleop(time_allowance=30)` | 请求机器人运行辅助遥操作（assisted teleop）action |
| `cancelTask()` | 取消正在进行的任务（含 route 任务） |
| `isTaskComplete(task=RunningTask.NONE)` | 检查任务是否完成，超时 `100ms`；完成返回 `True`，仍在进行返回 `False`。需提供长时任务的 task ID（follow path、compute and track route 等） |
| `getFeedback(task=RunningTask.NONE)` | 获取任务反馈，返回 action server feedback 消息；需提供所请求任务的 task ID |
| `getResult()` | 获取任务最终结果，应在 `isTaskComplete` 返回 `True` 后调用；返回 action server result 消息 |
| `getPath(start, goal, planner_id='', use_start=False)` | 获取从起点到终点 `PoseStamped` 的路径，类型为 `nav_msgs/Path` |
| `getPathThroughPoses(start, goals, planner_id='', use_start=False)` | 获取从起点途经一组目标（`PoseStamped` 列表）的路径，类型为 `nav_msgs/Path` |
| `getRoute(start, goal, use_start=False)` | 根据起点/终点 nodeID 或 `PoseStamped` 获取路由；若给定 start 则使用，否则用 TF 获取机器人位姿 |
| `getAndTrackRoute(start, goal, use_start=False)` | 根据起点/终点 NodeID 或 `PoseStamped` 获取并跟踪路由；若给定 start 则使用，否则用 TF 获取机器人位姿 |
| `dockRobot(dock_pose, dock_type)` | 在给定对接位姿与类型处尝试对接，不使用已知 dock 数据库 |
| `dockRobot(dock_id)` | 在已知 dock 数据库中按 dock ID 尝试对接 |
| `undockRobot(dock_type="")` | 脱离对接。若对接由 docking server 实例完成，则可不指定类型 |
| `smoothPath(path, smoother_id='', max_duration=2.0, check_for_collision=False)` | 平滑给定的 `nav_msgs/Path` |
| `changeMap(map_filepath)` | 请求将当前地图切换为 `map_filepath` 对应 yaml |
| `clearAllCostmaps()` | 清空全局与局部代价地图 |
| `clearLocalCostmap()` | 清空局部代价地图 |
| `clearGlobalCostmap()` | 清空全局代价地图 |
| `clearLocalCostmapAroundPose(PoseStamped, distance)` | 清空给定位姿周围的局部代价地图 |
| `clearGlobalCostmapAroundPose(PoseStamped, distance)` | 清空给定位姿周围的全局代价地图 |
| `clearCostmapExceptRegion(distance)` | 清空当前机器人位姿周围（保留区域外）的局部代价地图 |
| `getGlobalCostmap()` | 返回全局代价地图，`nav2_msgs/Costmap` |
| `getLocalCostmap()` | 返回局部代价地图，`nav2_msgs/Costmap` |
| `toggleCollisionMonitor(enable)` | 打开（`True`）或关闭（`False`）碰撞监视器 |
| `followObjectByTopic(topic, max_duration=0)` | 通过订阅给定话题请求机器人跟随物体 |
| `followObjectByFrame(frame, max_duration=0)` | 通过给定坐标系请求机器人跟随物体 |
| `waitUntilNav2Active(navigator='bt_navigator', localizer='amcl')` | 阻塞直到 Nav2 完全上线且生命周期节点处于 active；配合 autostart 或外部生命周期拉起使用。可指定自定义 navigator 与 localizer 节点 |
| `lifecycleStartup()` | 向所有生命周期管理服务器发送请求，使其进入 active；在 `autostart` 为 `False` 且希望由本程序控制 Nav2 生命周期时使用 |
| `lifecycleShutdown()` | 向所有生命周期管理服务器发送请求以关闭它们 |
| `destroyNode()` | 释放对象占用的资源 |

## Costmap API

这是面向协议栈代价地图 2D 消息的 Python3 API，提供与 costmap 2d C++ API 类似的基本转换、get/set 与处理语义。

| Costmap Method | Description |
| --- | --- |
| `getSizeInCellsX()` | 获取地图宽度（单元格数） |
| `getSizeInCellsY()` | 获取地图高度（单元格数） |
| `getSizeInMetersX()` | 获取 X 轴地图尺寸（米） |
| `getSizeInMetersY()` | 获取 Y 轴地图尺寸（米） |
| `getOriginX()` | 获取地图原点 X（米） |
| `getOriginY()` | 获取地图原点 Y（米） |
| `getResolution()` | 获取地图分辨率（m/cell） |
| `getGlobalFrameID()` | 获取全局 `frame_id` |
| `getCostmapTimestamp()` | 获取代价地图时间戳 |
| `getCostXY(mx, my)` | 用地图坐标 `mx`（`int`）、`my`（`int`）获取单元格代价（`np.uint8`） |
| `getCostIdx(index)` | 用索引 `index`（`int`）获取单元格代价（`np.uint8`） |
| `setCost(mx, my, cost)` | 用地图坐标 `mx`（`int`）、`my`（`int`）设置单元格代价（`np.uint8`） |
| `mapToWorld(mx, my)` | 用地图坐标 `mx`、`my`（`int`）得到世界坐标 `wx`、`wy`（`float`，米） |
| `worldToMapValidated(wx, wy)` | 用世界坐标 `wx`、`wy`（`float`，米）得到地图坐标 `mx`、`my`（`int`）；坐标无效时返回 `(None, None)` |
| `getIndex(mx, my)` | 用地图坐标 `mx`、`my`（`int`）得到单元格索引（`int`） |

## Footprint Collision Checker API

这是足迹碰撞检查器的 Python3 API，提供在给定地图中操作坐标并计算足迹代价所需的方法。

| Footprint Collision Checker Method | Description |
| --- | --- |
| `footprintCost(footprint)` | 在足迹（`Polygon`）隐含给出的位姿处检查碰撞 |
| `lineCost(x0, x1, y0, y1, step_size=0.5)` | 沿线迭代所有点并检查碰撞；线由 `x0, y0, x1, y1, step_size`（`int` 或 `float`）定义 |
| `worldToMapValidated(wx, wy)` | 用世界坐标 `wx`、`wy`（`float`，米）得到地图坐标 `mx`、`my`（`int`）；无效时返回 `(None, None)`。若尚未通过 `setCostmap(costmap)` 设置代价地图，则返回 `None` |
| `pointCost(x, y)` | 用地图坐标 XY 获取点代价（`int`） |
| `setCostmap(costmap)` | 指定足迹碰撞检查器使用的代价地图（`PyCostmap2D`） |
| `footprintCostAtPose(x, y, theta, footprint)` | 在地图坐标系下特定位姿处获取足迹代价：`x, y, theta`（`float`），`footprint`（`Polygon`） |

## Examples and Demos（示例与演示）

以上均可在该 [package](https://github.com/ros-navigation/navigation2/tree/main/nav2_simple_commander) 中找到。

<img src="https://docs.nav2.org/rolling/configuration_and_development/simple_commander_api/assets/readme.gif" alt="readme.gif" width="800">

`nav2_simple_commander` 提供若干示例，展示可用的 API 函数：

- `example_nav_to_pose.py` — 演示 navigate to pose 能力及若干辅助方法
- `example_nav_through_poses.py` — 演示 navigate through poses 能力及若干辅助方法
- `example_waypoint_follower.py` — 演示航点跟随能力及若干辅助方法
- `example_follow_path.py` — 演示路径跟随能力及路径平滑等辅助方法
- `example_assisted_teleop.py` — 演示辅助遥操作能力
- `example_route.py` — 演示 route server 相关能力

`nav2_simple_commander` 还提供若干演示，展示可用该 API 构建的简单自主应用：

- `demo_security.py` — 简单安防机器人应用：用 Navigate Through Poses 沿安防路线无限巡逻
- `demo_picking.py` — 简单拣货应用：用 Navigate To Pose 开到仓库货架取货或由人放入篮中，再送到发货目的地
- `demo_inspection.py` — 简单货架巡检应用：用 Waypoint Follower 与 task executor 对货架拍照、RFID 扫描等，分析货架状态并定位仓库中的物品

---

相关迁移说明：

- [Galactic：Simple (Python) Commander](../migration-guides/04_galactic.md)
- [Humble：Simple Commander Python API](../migration-guides/05_humble.md)
- [Iron：Simple Commander API 多机器人 Namespace](../migration-guides/06_iron.md)
