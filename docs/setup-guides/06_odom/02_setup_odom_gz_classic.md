# 设置里程计 - Gazebo Classic

> 原文：[Setting Up Odometry - Gazebo Classic](https://docs.nav2.org/setup_guides/odom/setup_odom_gz_classic.html)  
> 所属：[Setup Guides](../index.md)

本指南介绍如何将机器人的里程计系统与 Nav2 集成。首先简要介绍里程计，以及 Nav2 正常运行所需发布的消息与变换；随后通过两种不同场景说明如何设置里程计：第一种针对已配备轮式编码器的机器人；第二种使用 Gazebo 在 `sam_bot`（上一节构建的机器人）上模拟可工作的里程计系统。

> **参见**  
> 本教程的完整源代码位于 [navigation2_tutorials](https://github.com/ros-navigation/navigation2_tutorials/tree/humble/sam_bot_description) 仓库的 `sam_bot_description` 包中。该仓库包含完成本指南全部教程后的完整代码。

## 里程计简介

里程计系统根据机器人运动提供局部准确的位姿与速度估计。里程计信息可来自 IMU、激光雷达、雷达、VIO、轮式编码器等多种传感器。需注意 IMU 会随时间漂移，而轮式编码器会随行驶距离漂移，因此二者常配合使用以抵消各自的缺点。

`odom` 坐标系及其相关变换通过机器人的里程计系统发布连续但随时间或距离（取决于传感器类型与漂移）逐渐失准的定位信息。尽管如此，该信息仍可用于机器人在近邻范围内的导航（例如避障）。若要长期获得持续准确的里程计信息，`map` 坐标系提供全局准确信息，用于校正 `odom` 坐标系。

如前几节指南及 [REP 105](https://www.ros.org/reps/rep-0105.html) 所述，`odom` 坐标系通过 `odom` => `base_link` 变换与系统其余部分及 Nav2 连接。该变换由 tf2 广播器或 `robot_localization` 等框架发布，后者还提供额外功能。我们将在后续章节进一步介绍 `robot_localization`。

除必需的 `odom` => `base_link` 变换外，Nav2 还要求发布 `nav_msgs/Odometry` 消息，因为该消息提供机器人的速度信息。`nav_msgs/Odometry` 消息包含以下内容：

```
# This represents estimates of position and velocity in free space.
# The pose in this message should be specified in the coordinate frame given by header.frame_id
# The twist in this message should be specified in the coordinate frame given by the child_frame_id

# Includes the frame id of the pose parent.
std_msgs/Header header

# Frame id the pose is pointing at. The twist is in this coordinate frame.
string child_frame_id

# Estimated pose that is typically relative to a fixed world frame.
geometry_msgs/PoseWithCovariance pose

# Estimated linear and angular velocity relative to child_frame_id.
geometry_msgs/TwistWithCovariance twist

```

该消息给出机器人位姿与速度的估计值。`header` 消息在指定坐标系中提供带时间戳的数据。`pose` 消息给出机器人相对于 `header.frame_id` 所指定坐标系的位置与朝向。`twist` 消息给出相对于 `child_frame_id` 所定义坐标系的线速度与角速度。

## 在机器人上设置里程计

为 Nav2 设置物理机器人的里程计系统，很大程度上取决于机器人可用的里程计传感器。由于机器人配置组合众多，本教程不涵盖具体安装步骤，而是提供基本示例与实用资源，帮助你将机器人配置为可用于 Nav2。

首先以轮式编码器作为里程计源的机器人为例。注意 Nav2 并不强制要求轮式编码器，但大多数配置中都会使用。设置里程计的目标是计算里程计信息，并通过 ROS 2 发布 `nav_msgs/Odometry` 消息以及 `odom` => `base_link` 变换。计算该信息需要编写代码，将轮式编码器信息转换为里程计信息，类似下面片段：

```
linear = (right_wheel_est_vel + left_wheel_est_vel) / 2
angular = (right_wheel_est_vel - left_wheel_est_vel) / wheel_separation;

```

`right_wheel_est_vel` 与 `left_wheel_est_vel` 分别为右、左轮的估计速度，`wheel_separation` 为两轮间距。`right_wheel_est_vel` 与 `left_wheel_est_vel` 的值可通过轮关节位置随时间的变化获得，随后可用于发布 Nav2 所需内容。基本示例见 Navigation 文档中的里程计教程[此处](http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom/)。

我们推荐通过 `ros2_control` 框架手动发布上述信息的替代方案。`ros2_control` 包含 ROS 2 中用于机器人实时控制的多个包。对于轮式编码器，`ros2_control` 在 `ros2_controller` 包中提供 `diff_drive_controller`（差速驱动控制器）。`diff_drive_controller` 订阅 `cmd_vel` 话题上发布的 `geometry_msgs/Twist` 消息，计算里程计信息，并在 `odom` 话题上发布 `nav_msgs/Odometry` 消息。`ros2_control` 中还有处理其他类型传感器的包。

> **参见**  
> 更多信息请参阅 [ros2_control 文档](https://ros-controls.github.io/control.ros.org/)以及 [diff_drive_controller 的 GitHub 仓库](https://github.com/ros-controls/ros2_controllers/tree/master/diff_drive_controller/)。

对于 IMU、VIO 等其他类型传感器，其对应 ROS 驱动文档应说明如何发布里程计信息。请记住 Nav2 需要发布 `nav_msgs/Odometry` 消息与 `odom` => `base_link` 变换，设置里程计系统时应以此为目标。

## 使用 Gazebo 模拟里程计系统

本节使用 Gazebo 模拟本教程系列上一节构建的 `sam_bot` 的里程计系统。可先阅读该指南，或直接获取[完整源码](https://github.com/ros-navigation/navigation2_tutorials/tree/humble/sam_bot_description/)。

> **注意**  
> 若你使用自己的物理机器人且已设置好里程计传感器，可跳过本节，直接进入下一节：我们将融合 IMU 与里程计消息，以提供平滑的 `odom` => `base_link` 变换。

本节概览：首先配置 Gazebo 及与 ROS 2 协同工作所需的包；接着添加 Gazebo 插件，分别模拟 IMU 传感器与差速驱动里程计系统，以发布 `sensor_msgs/Imu` 与 `nav_msgs/Odometry` 消息；最后在 Gazebo 环境中生成 `sam_bot`，并验证 ROS 2 上发布的 `sensor_msgs/Imu` 与 `nav_msgs/Odometry` 消息。

### 环境与前置条件

[Gazebo](http://classic.gazebosim.org/) 是 3D 仿真器，可在模拟环境中观察虚拟机器人的行为。要在 ROS 2 中使用 Gazebo，请按 [Gazebo 安装文档](http://classic.gazebosim.org/tutorials?cat=install) 完成安装。

首先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash
```

然后安装 `gazebo_ros_pkgs` 包，以便在 Gazebo 中模拟里程计并用 ROS 2 控制机器人：

```
sudo apt install ros-$ROS_DISTRO-gazebo-ros-pkgs
```

可按[此处说明](http://classic.gazebosim.org/tutorials?tut=ros2_installing&cat=connect_ros#TestingGazeboandROS2integration)测试 ROS 2 与 Gazebo 环境是否配置成功。

注意我们使用 URDF 描述 `sam_bot`。但 Gazebo 使用[仿真描述格式（SDF）](http://sdformat.org/)在仿真环境中描述机器人。幸运的是，Gazebo 会自动将兼容的 URDF 文件翻译为 SDF。URDF 与 Gazebo 兼容的主要要求是每个 `<link>` 元素内包含 `<inertia>` 元素。`sam_bot` 的 URDF 已满足该要求，因此可直接用于 Gazebo。

> **参见**  
> 有关在 Gazebo 中使用 URDF 的更多信息，请参阅[教程：在 Gazebo 中使用 URDF](http://classic.gazebosim.org/tutorials/?tut=ros_urdf)。

### 向 URDF 添加 Gazebo 插件

现在向 URDF 添加 Gazebo 的 IMU 传感器与差速驱动插件。要了解 Gazebo 中可用的不同插件，请参阅[教程：在 Gazebo 中使用 ROS 插件](http://classic.gazebosim.org/tutorials?tut=ros_gzplugins)。

对于本机器人，使用 [GazeboRosImuSensor](http://classic.gazebosim.org/tutorials?tut=ros_gzplugins#IMUsensor(GazeboRosImuSensor))，这是一种 SensorPlugin。SensorPlugin 必须附着在某个 link 上，因此创建 `imu_link` 以安装 IMU 传感器。该 link 将在 `<gazebo>` 元素下引用。接下来将 `/demo/imu` 设为 IMU 发布信息的话题，并按 [REP145](https://www.ros.org/reps/rep-0145.html) 将 `initialOrientationAsReference` 设为 `false`。还将使用 Gazebo 的[传感器噪声模型](http://classic.gazebosim.org/tutorials?tut=sensor_noise)为传感器配置添加噪声。

按上述说明，在 URDF 的 `</robot>` 行之前添加 IMU 传感器插件：

```
<link name="imu_link">
  <visual>
    <geometry>
      <box size="0.1 0.1 0.1"/>
    </geometry>
  </visual>

  <collision>
    <geometry>
      <box size="0.1 0.1 0.1"/>
    </geometry>
  </collision>

  <xacro:box_inertia m="0.1" w="0.1" d="0.1" h="0.1"/>
</link>

<joint name="imu_joint" type="fixed">
  <parent link="base_link"/>
  <child link="imu_link"/>
  <origin xyz="0 0 0.01"/>
</joint>

 <gazebo reference="imu_link">
  <sensor name="imu_sensor" type="imu">
   <plugin filename="libgazebo_ros_imu_sensor.so" name="imu_plugin">
      <ros>
        <namespace>/demo</namespace>
        <remapping>~/out:=imu</remapping>
      </ros>
      <initial_orientation_as_reference>false</initial_orientation_as_reference>
    </plugin>
    <always_on>true</always_on>
    <update_rate>100</update_rate>
    <visualize>true</visualize>
    <imu>
      <angular_velocity>
        <x>
          <noise type="gaussian">
            <mean>0.0</mean>
            <stddev>2e-4</stddev>
            <bias_mean>0.0000075</bias_mean>
            <bias_stddev>0.0000008</bias_stddev>
          </noise>
        </x>
        <y>
          <noise type="gaussian">
            <mean>0.0</mean>
            <stddev>2e-4</stddev>
            <bias_mean>0.0000075</bias_mean>
            <bias_stddev>0.0000008</bias_stddev>
          </noise>
        </y>
        <z>
          <noise type="gaussian">
            <mean>0.0</mean>
            <stddev>2e-4</stddev>
            <bias_mean>0.0000075</bias_mean>
            <bias_stddev>0.0000008</bias_stddev>
          </noise>
        </z>
      </angular_velocity>
      <linear_acceleration>
        <x>
          <noise type="gaussian">
            <mean>0.0</mean>
            <stddev>1.7e-2</stddev>
            <bias_mean>0.1</bias_mean>
            <bias_stddev>0.001</bias_stddev>
          </noise>
        </x>
        <y>
          <noise type="gaussian">
            <mean>0.0</mean>
            <stddev>1.7e-2</stddev>
            <bias_mean>0.1</bias_mean>
            <bias_stddev>0.001</bias_stddev>
          </noise>
        </y>
        <z>
          <noise type="gaussian">
            <mean>0.0</mean>
            <stddev>1.7e-2</stddev>
            <bias_mean>0.1</bias_mean>
            <bias_stddev>0.001</bias_stddev>
          </noise>
        </z>
      </linear_acceleration>
    </imu>
  </sensor>
</gazebo>

```

接下来添加差速驱动 ModelPlugin。配置插件使 `nav_msgs/Odometry` 消息发布到 `/demo/odom` 话题。左、右轮关节设为 `sam_bot` 的轮子关节；轮距与轮直径分别按已定义的 `wheel_ygap` 与 `wheel_radius` 取值。

在 IMU 插件的 `</gazebo>` 标签之后，向 URDF 添加以下内容：

```
<gazebo>
  <plugin name='diff_drive' filename='libgazebo_ros_diff_drive.so'>
    <ros>
      <namespace>/demo</namespace>
    </ros>

    <!-- wheels -->
    <left_joint>drivewhl_l_joint</left_joint>
    <right_joint>drivewhl_r_joint</right_joint>

    <!-- kinematics -->
    <wheel_separation>0.4</wheel_separation>
    <wheel_diameter>0.2</wheel_diameter>

    <!-- limits -->
    <max_wheel_torque>20</max_wheel_torque>
    <max_wheel_acceleration>1.0</max_wheel_acceleration>

    <!-- output -->
    <publish_odom>true</publish_odom>
    <publish_odom_tf>false</publish_odom_tf>
    <publish_wheel_tf>true</publish_wheel_tf>

    <odometry_frame>odom</odometry_frame>
    <robot_base_frame>base_link</robot_base_frame>
  </plugin>
</gazebo>

```

### Launch 与构建文件

现在编辑 launch 文件 [launch/display.launch.py](https://github.com/ros-navigation/navigation2_tutorials/blob/master/sam_bot_description/launch/display.launch.py)，在 Gazebo 中生成 `sam_bot`。由于将仿真机器人，可删除 joint state publisher 的 GUI，在 `generate_launch_description()` 内删除以下行：

```
joint_state_publisher_gui_node = launch_ros.actions.Node(
  package='joint_state_publisher_gui',
  executable='joint_state_publisher_gui',
  name='joint_state_publisher_gui',
  condition=launch.conditions.IfCondition(LaunchConfiguration('gui'))
)

```

删除以下 gui 参数：

```
DeclareLaunchArgument(name='gui', default_value='True',
                      description='Flag to enable joint_state_publisher_gui')

```

删除 condition 与 parameters，并为 `joint_state_publisher_node` 添加参数：

```
joint_state_publisher_node = launch_ros.actions.Node(
  package='joint_state_publisher',
  executable='joint_state_publisher',
  name='joint_state_publisher',
  arguments=[default_model_path], #Add this line
  parameters=[{'robot_description': Command(['xarcro ', default_model_path])}], #Remove this line
  condition=launch.conditions.UnlessCondition(LaunchConfiguration('gui')) # Remove this line
)

```

打开 [package.xml](https://github.com/ros-navigation/navigation2_tutorials/blob/master/sam_bot_description/package.xml)，删除以下行：

```
<exec_depend>joint_state_publisher_gui</exec_depend>

```

要启动 Gazebo，在 `display.launch.py` 的 `joint_state_publisher_node,` 行之前添加：

```
launch.actions.ExecuteProcess(cmd=['gazebo', '--verbose', '-s', 'libgazebo_ros_init.so', '-s', 'libgazebo_ros_factory.so'], output='screen'),

```

再添加在 Gazebo 中生成 `sam_bot` 的节点。再次打开 [launch/display.launch.py](https://github.com/ros-navigation/navigation2_tutorials/blob/master/sam_bot_description/launch/display.launch.py)，在 `return launch.LaunchDescription([` 行之前粘贴：

```
spawn_entity = launch_ros.actions.Node(
  package='gazebo_ros',
  executable='spawn_entity.py',
  arguments=['-entity', 'sam_bot', '-topic', 'robot_description'],
  output='screen'
)

```

然后在 `rviz_node` 行之前添加 `spawn_entity,`，如下所示：

```
      robot_state_publisher_node,
      spawn_entity,
      rviz_node
])

```

### 构建、运行与验证

运行包以检查系统中 `/demo/imu` 与 `/demo/odom` 话题是否活跃。

进入项目根目录并执行：

```
colcon build
. install/setup.bash
ros2 launch sam_bot_description display.launch.py
```

Gazebo 应启动，并显示 `sam_bot` 的 3D 模型：

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/odom/assets/gazebo_sam_bot.png" alt="gazebo_sam_bot.png" width="800">

</p>

要查看系统中的活跃话题，打开新终端并执行：

```
ros2 topic list
```

话题列表中应包含 `/demo/imu` 与 `/demo/odom`。

要查看话题详细信息，执行：

```
ros2 topic info /demo/imu
ros2 topic info /demo/odom

```

输出应类似如下：

```
Type: sensor_msgs/msg/Imu
Publisher count: 1
Subscription count: 0

```

```
Type: nav_msgs/msg/Odometry
Publisher count: 1
Subscription count: 0

```

可见 `/demo/imu` 话题发布 `sensor_msgs/Imu` 类型消息，而 `/demo/odom` 话题发布 `nav_msgs/Odometry` 类型消息。这些话题上的信息分别来自 Gazebo 对 IMU 传感器与差速驱动的仿真。注意这两个话题目前都没有订阅者。下一节将创建 `robot_localization` 节点，订阅这两个话题，并使用它们发布的消息为 Nav2 提供融合后的局部准确、平滑的里程计信息。

## 小结

本指南讨论了 Nav2 对里程计系统所期望的消息与变换，说明了如何设置里程计系统并验证发布的消息。
