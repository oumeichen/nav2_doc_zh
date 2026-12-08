# Following Server（跟随服务器）

> 原文：[Following Server](https://docs.nav2.org/configuration/packages/configuring-following-server.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_following/opennav_following)。

`opennav_following` 中的 Following Server 实现了跟随检测 topic 或特定参考坐标系中动态对象的服务器。该服务器允许机器人跟随并保持与检测对象或特定坐标系的指定距离，使用基于 topic 的检测技术或坐标系跟踪。服务器设计为由 BT 应用或自主应用调用，以跟随移动对象。

## 参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `controller_frequency` | double | 50.0 | 跟随控制循环的控制频率（Hz）。 |
| `detection_timeout` | double | 2.0 | 等待检测到待跟随对象的超时时间（s）。 |
| `rotate_to_object_timeout` | double | 10.0 | 检测丢失时旋转搜索对象的超时时间（s）。 |
| `static_object_timeout` | double | -1.0 | 对象保持静止时停止跟随的超时时间（s）。若为 -1.0，机器人将无限跟随。 |
| `linear_tolerance` | double | 0.15 | 认为已到达目标位置的线性容差（m）。 |
| `angular_tolerance` | double | 0.15 | 认为已到达目标朝向的角容差（rad）。 |
| `max_retries` | int | 3 | 检测或控制失败时的最大重试次数。 |
| `base_frame` | string | `"base_link"` | 控制律使用的机器人基座坐标系。 |
| `fixed_frame` | string | `"odom"` | 使用的固定坐标系，建议使用平滑的里程计坐标系而非 map。 |
| `filter_coef` | double | 0.1 | 平滑对象位姿检测的滤波系数。 |
| `desired_distance` | double | 1.0 | 与跟随对象保持的期望距离（m）。 |
| `skip_orientation` | bool | true | 若为 true，忽略检测对象的朝向，从机器人位置指向该对象。 |
| `search_by_rotating` | bool | false | 若为 true，丢失对象检测时机器人将原地旋转以尝试重新找到对象。 |
| `search_angle` | double | M_PI_2 | 搜索对象时的最大旋转角（rad）。 |
| `odom_topic` | string | `"odom"` | 用于获取机器人当前速度的里程计 topic。 |
| `odom_duration` | double | 0.3 | 缓冲里程计命令以估计机器人速度的时间（s）。 |
| `transform_tolerance` | double | 0.1 | 发布变换的向后时间戳偏移，表示该变换在未来一段时间内有效。 |

## 示例

```
following_server:
  ros__parameters:
    controller_frequency: 50.0
    detection_timeout: 2.0
    rotate_to_object_timeout: 10.0
    static_object_timeout: 30.0  # -1.0 for indefinite following
    linear_tolerance: 0.15
    angular_tolerance: 0.15
    max_retries: 3
    base_frame: "base_link"
    fixed_frame: "odom"
    filter_coef: 0.1
    desired_distance: 1.0
    skip_orientation: true
    search_by_rotating: false
    odom_topic: "odom"
    odom_duration: 0.3
    transform_tolerance: 0.1

    # Controller configuration (inherited from docking controller)
    controller:
      k_phi: 3.0
      k_delta: 2.0
      beta: 0.4
      lambda: 2.0
      v_linear_min: 0.1
      v_linear_max: 0.5
      v_angular_max: 1.0
      slowdown_radius: 0.15
      use_collision_detection: false
      transform_tolerance: 0.1

```
