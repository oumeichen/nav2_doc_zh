# 使用 Robot Localization 平滑里程计

> 原文：[Smoothing Odometry using Robot Localization](https://docs.nav2.org/setup_guides/odom/setup_robot_localization.html)  
> 所属：[Setup Guides](../index.md)

本教程介绍如何融合多种里程计来源，通过 `robot_localization` 包获得平滑里程计，并说明如何使用 `robot_localization` 发布 `odom` => `base_link` 变换。

`robot_localization` 包用于从 `N` 个里程计传感器输入提供融合且局部准确的平滑里程计信息。这些信息可通过 `nav_msgs/Odometry`、`sensor_msgs/Imu`、`geometry_msgs/PoseWithCovarianceStamped` 与 `geometry_msgs/TwistWithCovarianceStamped` 消息提供给该包。

常见机器人配置至少包含轮式编码器与 IMU 作为里程计传感器来源。当向 `robot_localization` 提供多个来源时，它可通过状态估计节点融合各传感器提供的里程计信息。这些节点使用扩展卡尔曼滤波（`ekf_node`）或无迹卡尔曼滤波（`ukf_node`）实现融合。此外，该包还实现 `navsat_transform_node`，在使用 GPS 时将地理坐标变换到机器人世界坐标系。

若已在配置中启用，`robot_localization` 包通过 `odometry/filtered` 与 `accel/filtered` 话题发布融合后的传感器数据。它还可以在 `/tf` 话题上发布 `odom` => `base_link` 变换。注意：若你已完成[设置里程计 - Gazebo](01_setup_odom_gz.md)，需要从 `bridge_config.yaml` 中移除 `/tf` 桥接，以便从 `ekf_node` 而非 Gazebo 获取变换。

> **参见**  
> 有关 `robot_localization` 的更多细节，请参阅官方 [Robot Localization 文档](http://docs.ros.org/en/noetic/api/robot_localization/html/index.html)。

若机器人只能提供单一里程计来源，使用 `robot_localization` 除平滑外效果有限。此时可在单一里程计源节点中通过 tf2 广播器发布变换作为替代方案。你仍可选择使用 `robot_localization` 发布变换，输出中可能仍能观察到一定平滑效果。

> **参见**  
> 有关如何编写 tf2 广播器，请参阅编写 tf2 广播器[（C++）](https://docs.ros.org/en/rolling/Tutorials/Tf2/Writing-A-Tf2-Broadcaster-Cpp.html)[（Python）](https://docs.ros.org/en/rolling/Tutorials/Tf2/Writing-A-Tf2-Broadcaster-Py.html)。

本节其余部分展示如何使用 `robot_localization` 融合 `sam_bot` 的传感器：使用 `/demo/imu` 上发布的 `sensor_msgs/Imu` 消息与 `/demo/odom` 上发布的 `nav_msgs/Odometry` 消息，并在 `odometry/filtered`、`accel/filtered` 与 `/tf` 话题上发布数据。

## 配置 Robot Localization

现在配置 `robot_localization` 包，使用扩展卡尔曼滤波（`ekf_node`）融合里程计信息并发布 `odom` => `base_link` 变换。

首先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash
```

然后安装 `robot_localization` 包：

```
sudo apt install ros-$ROS_DISTRO-robot-localization

```

接下来使用 YAML 文件指定 `ekf_node` 的参数。在项目根目录创建 `config` 目录，并创建 `ekf.yaml` 文件。将以下代码复制到 `ekf.yaml`：

```
### ekf config file ###
ekf_filter_node:
    ros__parameters:
# The frequency, in Hz, at which the filter will output a position estimate. Note that the filter will not begin
# computation until it receives at least one message from one of the inputs. It will then run continuously at the
# frequency specified here, regardless of whether it receives more measurements. Defaults to 30 if unspecified.
        frequency: 30.0

# ekf_localization_node and ukf_localization_node both use a 3D omnidirectional motion model. If this parameter is
# set to true, no 3D information will be used in your state estimate. Use this if you are operating in a planar
# environment and want to ignore the effect of small variations in the ground plane that might otherwise be detected
# by, for example, an IMU. Defaults to false if unspecified.
        two_d_mode: false

# Whether to publish the acceleration state. Defaults to false if unspecified.
        publish_acceleration: true

# Whether to broadcast the transformation over the /tf topic. Defaults to true if unspecified.
        publish_tf: true

# 1. Set the map_frame, odom_frame, and base_link frames to the appropriate frame names for your system.
#     1a. If your system does not have a map_frame, just remove it, and make sure "world_frame" is set to the value of odom_frame.
# 2. If you are fusing continuous position data such as wheel encoder odometry, visual odometry, or IMU data, set "world_frame"
#    to your odom_frame value. This is the default behavior for robot_localization's state estimation nodes.
# 3. If you are fusing global absolute position data that is subject to discrete jumps (e.g., GPS or position updates from landmark
#    observations) then:
#     3a. Set your "world_frame" to your map_frame value
#     3b. MAKE SURE something else is generating the odom->base_link transform. Note that this can even be another state estimation node
#         from robot_localization! However, that instance should *not* fuse the global data.
        map_frame: map              # Defaults to "map" if unspecified
        odom_frame: odom            # Defaults to "odom" if unspecified
        base_link_frame: base_link  # Defaults to "base_link" if unspecified
        world_frame: odom           # Defaults to the value of odom_frame if unspecified

        odom0: demo/odom
        odom0_config: [false, false, false,
                      false, false, false,
                      true, true, false,
                      false, false, true,
                      false, false, false]

        imu0: demo/imu
        imu0_config: [false, false, false,
                      false, false, false,
                      false, false, false,
                      false, false, true,
                      false, false, false]

```

本配置定义了 `frequency`、`two_d_mode`、`publish_acceleration`、`publish_tf`、`map_frame`、`odom_frame`、`base_link_frame` 与 `world_frame` 等参数值。有关可修改的其他参数，请参阅[状态估计节点参数](http://docs.ros.org/en/melodic/api/robot_localization/html/state_estimation_nodes.html#parameters)；示例 `efk.yaml` 见[此处](https://github.com/cra-ros-pkg/robot_localization/blob/ros2/params/ekf.yaml)。

要向 `ekf_filter_node` 添加传感器输入，在其基础名称（odom、imu、pose、twist）后按序号递增。本例中滤波器有一个 `nav_msgs/Odometry` 与一个 `sensor_msgs/Imu` 输入，因此使用 `odom0` 与 `imu0`。将 `odom0` 设为 `demo/odom`，即发布 `nav_msgs/Odometry` 的话题。类似地，将 `imu0` 设为发布 `sensor_msgs/Imu` 的话题 `demo/imu`。

要理解 `robot_localization` 的配置方式及配置背后的原理，请参阅[配置 robot_localization](http://docs.ros.org/en/melodic/api/robot_localization/html/configuring_robot_localization.html)。

> **参见**  
> 有关 `robot_localization` 输入数据配置的更多建议，请参阅[为 robot_localization 准备数据](http://docs.ros.org/en/melodic/api/robot_localization/html/preparing_sensor_data.html#odometry)以及[配置 robot_localization](http://docs.ros.org/en/melodic/api/robot_localization/html/configuring_robot_localization.html)。

## Launch 与构建文件

现在将 `ekf_node` 加入 launch 文件。打开 `launch/display.launch.py`，在 `return launch.LaunchDescription([` 行之前粘贴：

```
robot_localization_node = Node(
    package='robot_localization',
    executable='ekf_node',
    name='ekf_filter_node',
    output='screen',
    parameters=[os.path.join(pkg_share, 'config/ekf.yaml'), {'use_sim_time': LaunchConfiguration('use_sim_time')}]
)

```

接下来在 `return launch.LaunchDescription([` 块内添加以下 launch 参数：

```
launch.actions.DeclareLaunchArgument(name='use_sim_time', default_value='True',
                                            description='Flag to enable use_sim_time'),

```

最后在 `rviz_node` 行上方添加 `robot_localization_node,` 以启动 robot localization 节点：

```
      robot_state_publisher_node,
      spawn_entity,
      robot_localization_node,
      rviz_node
])

```

接下来在包定义中添加 `robot_localization` 依赖。打开 `package.xml`，在最后一个 `<exec_depend>` 标签下方添加：

```
<exec_depend>robot_localization</exec_depend>

```

最后打开 `CMakeLists.txt`，在 `install(DIRECTORY...)` 中加入 `config` 目录，如下所示：

```
install(
  DIRECTORY src launch rviz config
  DESTINATION share/${PROJECT_NAME}
)

```

## 构建、运行与验证

现在构建并运行包。进入项目根目录并执行：

```
colcon build
. install/setup.bash
ros2 launch sam_bot_description display.launch.py

```

Gazebo 与 RViz 应启动。在 RViz 窗口中，你应能看到 `sam_bot` 的模型与 TF 坐标系：

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/odom/assets/rviz.png" alt="rviz.png" width="800">

</p>

接下来验证系统中 `odometry/filtered`、`accel/filtered` 与 `/tf` 话题是否活跃。打开新终端并执行：

```
ros2 topic list

```

话题列表中应包含 `odometry/filtered`、`accel/filtered` 与 `/tf`。

也可再次检查这些话题的订阅者数量，执行：

```
ros2 topic info /demo/imu
ros2 topic info /demo/odom

```

此时 `/demo/imu` 与 `/demo/odom` 应各有 1 个订阅者。

要验证 `ekf_filter_node` 是否为这些话题的订阅者，执行：

```
ros2 node info /ekf_filter_node

```

输出应如下所示：

```
/ekf_filter_node
Subscribers:
  /demo/imu: sensor_msgs/msg/Imu
  /demo/odom: nav_msgs/msg/Odometry
  /parameter_events: rcl_interfaces/msg/ParameterEvent
  /set_pose: geometry_msgs/msg/PoseWithCovarianceStamped
Publishers:
  /accel/filtered: geometry_msgs/msg/AccelWithCovarianceStamped
  /diagnostics: diagnostic_msgs/msg/DiagnosticArray
  /odometry/filtered: nav_msgs/msg/Odometry
  /parameter_events: rcl_interfaces/msg/ParameterEvent
  /rosout: rcl_interfaces/msg/Log
  /tf: tf2_msgs/msg/TFMessage
Service Servers:
   ...

```

从上述输出可见，`ekf_filter_node` 订阅 `/demo/imu` 与 `/demo/odom`，并在 `odometry/filtered`、`accel/filtered` 与 `/tf` 话题上发布。

还可用 tf2_echo 工具验证 `robot_localization` 是否发布 `odom` => `base_link` 变换。在单独的命令行终端运行：

```
ros2 run tf2_ros tf2_echo odom base_link

```

应看到类似下面的连续输出：

```
At time 8.842000000
- Translation: [0.003, -0.000, 0.127]
- Rotation: in Quaternion [-0.000, 0.092, 0.003, 0.996]
At time 9.842000000
- Translation: [0.002, -0.000, 0.127]
- Rotation: in Quaternion [-0.000, 0.092, 0.003, 0.996]

```

### 小结

本指南讨论了如何使用 `robot_localization` 融合多种里程计传感器以提供滤波与平滑后的里程计，并验证了 `robot_localization` 是否正确发布 `odom` => `base_link` 变换。
