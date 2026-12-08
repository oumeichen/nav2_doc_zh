# 设置里程计 - Gazebo

> 原文：[Setting Up Odometry - Gazebo](https://docs.nav2.org/setup_guides/odom/setup_odom_gz.html)  
> 所属：[Setup Guides](../index.md)

本指南介绍如何将机器人的里程计系统与 Nav2 集成。首先简要介绍里程计，以及 Nav2 正常运行所需发布的消息与变换；随后通过两种不同场景说明如何设置里程计：第一种针对已配备轮式编码器的机器人；第二种使用 Gazebo 在 `sam_bot`（上一节构建的机器人）上模拟可工作的里程计系统。

> **参见**  
> 本教程的完整源代码位于 [navigation2_tutorials](https://github.com/ros-navigation/navigation2_tutorials/tree/rolling/sam_bot_description) 仓库的 `sam_bot_description` 包中。该仓库包含完成本指南全部教程后的完整代码。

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
> 更多信息请参阅 [ros2_control 文档](https://control.ros.org/)以及 [diff_drive_controller 的 GitHub 仓库](https://github.com/ros-controls/ros2_controllers/tree/master/diff_drive_controller/)。

对于 IMU、VIO 等其他类型传感器，其对应 ROS 驱动文档应说明如何发布里程计信息。请记住 Nav2 需要发布 `nav_msgs/Odometry` 消息与 `odom` => `base_link` 变换，设置里程计系统时应以此为目标。

## 使用 Gazebo 模拟里程计系统

本节使用 Gazebo 模拟本教程系列上一节构建的 `sam_bot` 的里程计系统。可先阅读该指南，或直接获取[完整源码](https://github.com/ros-navigation/navigation2_tutorials/tree/rolling/sam_bot_description/)。

> **注意**  
> 若你使用自己的物理机器人且已设置好里程计传感器，可跳过本节，直接进入下一节：我们将融合 IMU 与里程计消息，以提供平滑的 `odom` => `base_link` 变换。

本节概览：首先配置 Gazebo 及与 ROS 2 协同工作所需的包；接着添加 Gazebo 插件，分别模拟 IMU 传感器与差速驱动里程计系统，以发布 `sensor_msgs/Imu` 与 `nav_msgs/Odometry` 消息；最后在 Gazebo 环境中生成 `sam_bot`，并验证 ROS 2 上发布的 `sensor_msgs/Imu` 与 `nav_msgs/Odometry` 消息。

### 环境与前置条件

[Gazebo](http://gazebosim.org/) 是 3D 仿真器，可在模拟环境中观察虚拟机器人的行为。要在 ROS 2 中使用 Gazebo，请按 [Gazebo 安装文档](https://gazebosim.org/docs/latest/ros_installation/) 完成安装。

首先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash
```

然后安装 ROS-Gazebo 集成包：

```
sudo apt install ros-$ROS_DISTRO-ros-gz
```

### 向 URDF/SDF 添加 Gazebo 插件

现在向 URDF/SDF 添加 Gazebo 的 IMU 传感器与差速驱动插件。要了解 Gazebo 中可用的不同传感器，请参阅[传感器文档](https://gazebosim.org/docs/latest/sensors)。

传感器必须附着在某个 link 上，因此创建 `imu_link` 以安装 IMU 传感器。若使用 URDF，该 link 将在 `<gazebo>` 元素下引用。接下来将 `/demo/imu` 设为 IMU 发布信息的话题，并按 [REP145](https://www.ros.org/reps/rep-0145.html) 将 `initialOrientationAsReference` 设为 `false`。还将使用 Gazebo 的[传感器噪声模型](https://classic.gazebosim.org/tutorials?tut=sensor_noise)为传感器配置添加噪声。

按上述说明配置 IMU 传感器。

在机器人 SDF 的 `</model>` 行之前添加以下内容：

```
<joint name='imu_joint' type='fixed'>
  <parent>base_link</parent>
  <child>imu_link</child>
  <pose relative_to="base_link">0.0 0.0 0.01 0 0 0</pose>
</joint>

<link name='imu_link'>
  <pose relative_to="imu_joint"/>
  <visual name="imu_link_visual">
    <geometry>
      <box><size>
        0.1 0.1 0.1
      </size></box>
    </geometry>
  </visual>

  <collision name="imu_link_collision">
    <geometry>
      <box><size>
        0.1 0.1 0.1
      </size></box>
    </geometry>
  </collision>

  <xacro:box_inertia m="0.1" w="0.1" d="0.1" h="0.1"/>

  <sensor name="imu_sensor" type="imu">
    <always_on>true</always_on>
    <update_rate>100</update_rate>
    <visualize>true</visualize>
    <topic>demo/imu</topic>
    <gz_frame_id>imu_link</gz_frame_id>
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
</link>

```

接下来添加 DiffDrive 插件与 JointStatePublisher 插件。配置插件使 `nav_msgs/Odometry` 消息发布到 `/demo/odom` 话题，`tf2_msgs/msg/TFMessage` 消息发布到 `/tf` 话题，两个轮子的 `sensor_msgs/msg/JointState` 消息发布到 `/joint_states`。左、右轮关节设为 `sam_bot` 的轮子关节；轮距与轮半径分别按已定义的 `wheel_ygap` 与 `wheel_radius` 取值。

在 SDF 中 IMU 传感器的 `</link>` 标签之后添加以下内容：

```
<plugin filename="gz-sim-diff-drive-system" name="gz::sim::systems::DiffDrive">
  <!-- wheels -->
  <left_joint>drivewhl_l_joint</left_joint>
  <right_joint>drivewhl_r_joint</right_joint>

  <!-- kinematics -->
  <wheel_separation>0.4</wheel_separation>
  <wheel_radius>${wheel_radius}</wheel_radius>

  <!-- limits -->
  <max_linear_acceleration>0.1</max_linear_acceleration>

  <!-- input -->
  <topic>/demo/cmd_vel</topic>

  <!-- output -->
  <odom_topic>/demo/odom</odom_topic>
  <tf_topic>/tf</tf_topic>

  <frame_id>odom</frame_id>
  <child_frame_id>base_link</child_frame_id>
</plugin>

<plugin
  filename="gz-sim-joint-state-publisher-system"
  name="gz::sim::systems::JointStatePublisher">
  <topic>joint_states</topic>
</plugin>

```

为简化起见，按下面方式修改 SDF 中的万向轮 link，将其摩擦系数设为接近零：

```
<link name="front_caster">
  <pose relative_to="caster_joint"/>

  <visual name="front_caster_visual">
    <geometry>
      <sphere>
        <radius>${(wheel_radius+wheel_zoff-(base_height/2))}</radius>
      </sphere>
    </geometry>
    <material>
      <ambient>0 1 1 1</ambient>
      <diffuse>0 1 1 1</diffuse>
    </material>
  </visual>

  <collision name="front_caster_collision">
    <geometry>
      <sphere>
        <radius>${(wheel_radius+wheel_zoff-(base_height/2))}</radius>
      </sphere>
    </geometry>
    <surface><friction><ode>
      <mu>0.001</mu>
      <mu2>0.001</mu2>
    </ode></friction></surface>
  </collision>

  <xacro:sphere_inertia m="0.5" r="${(wheel_radius+wheel_zoff-(base_height/2))}"/>
</link>

```

### 创建 ROS<->Gazebo 桥接

`ros_gz_bridge` 包中的桥接可将 Gazebo 话题翻译为 ROS 话题，反之亦然。需要以配置启动桥接，指定要桥接的话题。

在包的 `config` 目录下创建 `bridge_config.yaml`，并添加以下内容以定义 ROS 与 Gazebo 之间要桥接的话题：

```
---
- ros_topic_name: "/clock"
  gz_topic_name: "/clock"
  ros_type_name: "rosgraph_msgs/msg/Clock"
  gz_type_name: "gz.msgs.Clock"
  direction: GZ_TO_ROS

- ros_topic_name: "/demo/imu"
  gz_topic_name: "/demo/imu"
  ros_type_name: "sensor_msgs/msg/Imu"
  gz_type_name: "gz.msgs.IMU"
  direction: GZ_TO_ROS

# Topic published by DiffDrive plugin
- ros_topic_name: "/demo/odom"
  gz_topic_name: "/demo/odom"
  ros_type_name: "nav_msgs/msg/Odometry"
  gz_type_name: "gz.msgs.Odometry"
  direction: GZ_TO_ROS

# Topic published by JointStatePublisher plugin
- ros_topic_name: "/joint_states"
  gz_topic_name: "/joint_states"
  ros_type_name: "sensor_msgs/msg/JointState"
  gz_type_name: "gz.msgs.Model"
  direction: GZ_TO_ROS

# Topic subscribed to by DiffDrive plugin
- ros_topic_name: "/demo/cmd_vel"
  gz_topic_name: "/demo/cmd_vel"
  ros_type_name: "geometry_msgs/msg/TwistStamped"
  gz_type_name: "gz.msgs.Twist"
  direction: ROS_TO_GZ

- ros_topic_name: "/tf"
  gz_topic_name: "/tf"
  ros_type_name: "tf2_msgs/msg/TFMessage"
  gz_type_name: "gz.msgs.Pose_V"
  direction: GZ_TO_ROS

```

最后在 launch 文件中添加以下变量，供下一节告诉桥接配置文件位置：

```
bridge_config_path = os.path.join(pkg_share, 'config', 'bridge_config.yaml')

```

### 创建 Gazebo 世界

在包中创建 `world` 目录，并将[此代码](https://github.com/ros-navigation/navigation2_tutorials/blob/rolling/sam_bot_description/world/my_world.sdf)写入新文件 `my_world.sdf`：

还需将 `world` 目录加入 `CMakeLists.txt`。打开 [CMakeLists.txt](https://github.com/ros-navigation/navigation2_tutorials/blob/rolling/sam_bot_description/CMakeLists.txt)，在 `install(DIRECTORY…)` 中加入 `world` 目录，如下所示：

```
install(
  DIRECTORY src launch rviz config world
  DESTINATION share/${PROJECT_NAME}
)

```

最后在 launch 文件中添加以下变量，供下一节告诉 Gazebo 世界文件位置：

```
world_path = os.path.join(pkg_share, 'world', 'my_world.sdf')

```

### Launch 与构建文件

现在编辑 launch 文件，在 Gazebo 中生成 `sam_bot`。由于 JointStatePublisher 插件将发布 `joint_states`，可删除 joint state publisher 相关内容，在 `generate_launch_description()` 内删除以下行：

```
joint_state_publisher_node = Node(
    package='joint_state_publisher',
    executable='joint_state_publisher',
    name='joint_state_publisher',
    parameters=[{'robot_description': Command(['xacro ', default_model_path])}],
    condition=UnlessCondition(LaunchConfiguration('gui'))
)
joint_state_publisher_gui_node = Node(
    package='joint_state_publisher_gui',
    executable='joint_state_publisher_gui',
    name='joint_state_publisher_gui',
    condition=IfCondition(LaunchConfiguration('gui'))
)

```

从 `return LaunchDescription([])` 中删除：

```
DeclareLaunchArgument(name='gui', default_value='True', description='Flag to enable joint_state_publisher_gui'),
joint_state_publisher_node,
joint_state_publisher_gui_node,

```

打开 [package.xml](https://github.com/ros-navigation/navigation2_tutorials/blob/master/sam_bot_description/package.xml)，删除以下行：

```
<exec_depend>joint_state_publisher</exec_depend>
<exec_depend>joint_state_publisher_gui</exec_depend>

```

将 import 语句替换为以下内容。使用 `RosGzBridge` 启动 ROS 2 与 Gazebo 之间的桥接，使用 `GzServer` 启动 Gazebo 仿真。还导入 `get_package_share_directory`、`ExecuteProcess`、`IncludeLaunchDescription` 与 `PythonLaunchDescriptionSource`，以便进一步修改 launch 文件。

```
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, ExecuteProcess, IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import Command, LaunchConfiguration
from launch_ros.actions import Node
from ros_gz_bridge.actions import RosGzBridge
from ros_gz_sim.actions import GzServer

```

由于不再导入 `FindPackageShare`，改用 `get_package_share_directory` 查找包共享目录。编辑 `pkg_share` 变量定义：

```
pkg_share = get_package_share_directory('sam_bot_description')

```

添加启动 Gazebo 世界与生成机器人所需的两个变量：

```
ros_gz_sim_share = get_package_share_directory('ros_gz_sim')
gz_spawn_model_launch_source = os.path.join(ros_gz_sim_share, "launch", "gz_spawn_model.launch.py")

```

按以下方式修改 `robot_state_publisher`，使其 `use_sim_time`：

```
robot_state_publisher_node = Node(
    package='robot_state_publisher',
    executable='robot_state_publisher',
    parameters=[{'robot_description': Command(['xacro ', LaunchConfiguration('model')])}, {'use_sim_time': LaunchConfiguration('use_sim_time')}]
)

```

在 `LaunchDescription([])` 中声明 `use_sim_time` 参数，添加：

```
DeclareLaunchArgument(name='use_sim_time', default_value='True', description='Flag to enable use_sim_time'),

```

要在 Gazebo 中启动并生成 `sam_bot`，在 `display.launch.py` 的 `rviz_node` 定义之后添加：

```
gz_server = GzServer(
    world_sdf_file=world_path,
    container_name='ros_gz_container',
    create_own_container='True',
    use_composition='True',
)
ros_gz_bridge = RosGzBridge(
    bridge_name='ros_gz_bridge',
    config_file=bridge_config_path,
    container_name='ros_gz_container',
    create_own_container='False',
    use_composition='True',
)
spawn_entity = IncludeLaunchDescription(
    PythonLaunchDescriptionSource(gz_spawn_model_launch_source),
    launch_arguments={
        'world': 'my_world',
        'topic': '/robot_description',
        'entity_name': 'sam_bot',
        'z': '0.65',
    }.items(),
)

```

并在 `LaunchDescription([])` 中添加：

```
ExecuteProcess(cmd=['gz', 'sim', '-g'], output='screen'),
gz_server,
ros_gz_bridge,
spawn_entity,

```

最后在 `package.xml` 中添加：

```
<exec_depend>ros_gz_bridge</exec_depend>
<exec_depend>ros_gz_sim</exec_depend>

```

此时完整 launch 文件应如下：

```
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, ExecuteProcess, IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import Command, LaunchConfiguration
from launch_ros.actions import Node
from ros_gz_bridge.actions import RosGzBridge
from ros_gz_sim.actions import GzServer

def generate_launch_description():
    pkg_share = get_package_share_directory('sam_bot_description')
    ros_gz_sim_share = get_package_share_directory('ros_gz_sim')
    gz_spawn_model_launch_source = os.path.join(ros_gz_sim_share, "launch", "gz_spawn_model.launch.py")
    default_model_path = os.path.join(pkg_share, 'src', 'description', 'sam_bot_description.sdf')
    default_rviz_config_path = os.path.join(pkg_share, 'rviz', 'config.rviz')
    world_path = os.path.join(pkg_share, 'world', 'my_world.sdf')
    bridge_config_path = os.path.join(pkg_share, 'config', 'bridge_config.yaml')

    robot_state_publisher_node = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        parameters=[{'robot_description': Command(['xacro ', LaunchConfiguration('model')])}, {'use_sim_time': LaunchConfiguration('use_sim_time')}]
    )
    rviz_node = Node(
        package='rviz2',
        executable='rviz2',
        name='rviz2',
        output='screen',
        arguments=['-d', LaunchConfiguration('rvizconfig')],
    )
    gz_server = GzServer(
        world_sdf_file=world_path,
        container_name='ros_gz_container',
        create_own_container='True',
        use_composition='True',
    )
    ros_gz_bridge = RosGzBridge(
        bridge_name='ros_gz_bridge',
        config_file=bridge_config_path,
        container_name='ros_gz_container',
        create_own_container='False',
        use_composition='True',
    )
    spawn_entity = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(gz_spawn_model_launch_source),
        launch_arguments={
            'world': 'my_world',
            'topic': '/robot_description',
            'entity_name': 'sam_bot',
            'z': '0.65',
        }.items(),
    )

    return LaunchDescription([
        DeclareLaunchArgument(name='use_sim_time', default_value='True', description='Flag to enable use_sim_time'),
        DeclareLaunchArgument(name='model', default_value=default_model_path, description='Absolute path to robot model file'),
        DeclareLaunchArgument(name='rvizconfig', default_value=default_rviz_config_path, description='Absolute path to rviz config file'),
        ExecuteProcess(cmd=['gz', 'sim', '-g'], output='screen'),
        robot_state_publisher_node,
        rviz_node,
        gz_server,
        ros_gz_bridge,
        spawn_entity,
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

话题列表中应包含：

```
/clock
/demo/cmd_vel
/demo/imu
/demo/odom
/joint_states
/tf

```

要查看话题详细信息，执行：

```
ros2 topic info /topic

```

在 RViz 中将固定坐标系设为 `odom`，并执行以下命令移动机器人：

```
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true --remap cmd_vel:=/demo/cmd_vel

```

你应能在 Gazebo 与 RViz 中看到机器人移动。此处使用 `TwistStamped` 消息，因为自 ROS 2 Jazzy 起这已成为大多数包的标准。部分 Nav2 节点提供 `enable_stamped_cmd_vel` 参数，可设为 `true`；对于 Jazzy 及更新发行版，该参数默认为 `true`。

## 小结

本指南讨论了 Nav2 对里程计系统所期望的消息与变换，说明了如何设置里程计系统并验证发布的消息。
