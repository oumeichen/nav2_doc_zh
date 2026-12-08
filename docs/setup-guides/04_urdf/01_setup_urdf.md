# 配置 URDF（Setting Up The URDF）

> 原文：[Setting Up The URDF](https://docs.nav2.org/setup_guides/urdf/setup_urdf.html)  
> 所属：[First-Time Robot Setup Guide](../index.md)

> **注意**  
> 在后续教程中，你还将为 Gazebo 仿真配置 SDF。URDF 用于在硬件上（以及可能在仿真中）运行时设置机器人坐标系并描述机器人结构。SDF 是面向仿真器（如 Gazebo）的专用文件，描述仿真环境、模型（包括其坐标系及 Gazebo 特有信息）以及相应插件。我们将创建的 SDF 面向 Gazebo，但也可替换为适用于 Open3D Engine 或 Isaac Sim 的 SDF 或其他格式文件。

本指南将为一个简单的差速驱动机器人创建统一机器人描述格式（Unified Robot Description Format，URDF）文件，让你获得 URDF 的实践经验。我们还将配置 robot state publisher，并在 RViz 中可视化模型。最后，为仿真做准备，向 URDF 添加一些运动学属性。这些步骤对于表示机器人的全部传感器、硬件及坐标变换，以供导航使用，都是必要的。

> **参见**  
> 本教程完整源代码见 [navigation2_tutorials](https://github.com/ros-navigation/navigation2_tutorials/tree/master/sam_bot_description) 仓库中的 `sam_bot_description` 包。注意，该仓库包含完成本指南全部教程后的完整代码。

## URDF 与 Robot State Publisher

如上一篇教程所述，Navigation2 的要求之一是从 `base_link` 到各传感器与参考坐标系的变换。该变换树可以很简单，仅包含从 `base_link` 到 `laser_link` 的一条链路；也可以由位于不同位置的多个传感器组成，每个传感器各有坐标系。为所有这些坐标系变换分别创建发布器可能非常繁琐。因此，我们将使用 Robot State Publisher 包来发布变换。

Robot State Publisher 是 ROS 2 的一个包，与 tf2 包交互，发布所有可根据机器人几何与结构直接推断出的必要变换。我们只需提供正确的 URDF，它便会自动处理变换发布。这对复杂变换非常有用，但对较简单的变换树同样推荐。

统一机器人描述格式（URDF）是表示机器人模型的 XML 文件。在本教程中，它主要用于构建与机器人几何相关的变换树，但也有其他用途。例如，通过定义材质、网格等视觉组件，可在 ROS 的 3D 可视化工具 RViz 中显示机器人模型。又如，URDF 可用于定义机器人的物理属性，供 Gazebo 等物理仿真器模拟机器人在环境中的交互。

URDF 的另一重要特性是支持 Xacro（XML Macros），帮助编写更短、更易读的 XML，便于定义复杂机器人。我们可以用宏消除 URDF 中重复的 XML 块。Xacro 还便于定义可在整个 URDF 中复用的配置常量。

> **参见**  
> 若想进一步了解 URDF 与 Robot State Publisher，建议阅读官方 [URDF Documentation](http://wiki.ros.org/urdf) 与 [Robot State Publisher Documentation](http://wiki.ros.org/robot_state_publisher)。

## 环境配置（Setting Up the Environment）

本指南假定你已熟悉 ROS 2 及开发环境配置，因此本节步骤从简。

首先安装本教程将用到的额外 ROS 2 包。

先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash
```

然后安装所需包：

```
sudo apt install ros-$ROS_DISTRO-joint-state-publisher-gui
sudo apt install ros-$ROS_DISTRO-xacro
```

接下来创建项目目录，初始化 ROS 2 工作空间，并为机器人命名。我们将机器人命名为 `sam_bot`：

```
ros2 pkg create --build-type ament_cmake sam_bot_description
```

## 编写 URDF（Writing the URDF）

> **参见**  
> 本节旨在提供面向初学者的 URDF 构建入门。若想进一步了解 URDF 与 Xacro，建议阅读官方 [URDF Documentation](http://wiki.ros.org/urdf)。

工作空间就绪后，开始编写 URDF。下图是我们将要构建的机器人：

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/urdf/assets/base_bot_1.png" alt="base-bot_1.png" width="800">

</p>

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/urdf/assets/base_bot_2.png" alt="base-bot_2.png" width="800">

</p>

首先，在 `src/description` 下创建名为 `sam_bot_description.urdf` 的文件，并输入以下初始内容：

```
<?xml version="1.0"?>
<robot name="sam_bot" xmlns:xacro="http://ros.org/wiki/xacro">

</robot>
```

> **注意**  
> 以下代码片段应放在 `<robot>` 标签内。建议按本教程介绍顺序添加。文中部分片段带有行号，便于你了解插入位置；实际文件可能因空格使用而有所不同。行号假定你按指南顺序插入代码。

接下来，用 Xacro 属性定义一些将在整个 URDF 中复用的常量：

```
  <!-- Define robot constants -->
  <xacro:property name="base_width" value="0.31"/>
  <xacro:property name="base_length" value="0.42"/>
  <xacro:property name="base_height" value="0.18"/>

  <xacro:property name="wheel_radius" value="0.10"/>
  <xacro:property name="wheel_width" value="0.04"/>
  <xacro:property name="wheel_ygap" value="0.025"/>
  <xacro:property name="wheel_zoff" value="0.05"/>
  <xacro:property name="wheel_xoff" value="0.12"/>

  <xacro:property name="caster_xoff" value="0.14"/>
```

简要说明这些属性在 URDF 中的含义。`base_*` 属性定义机器人主底盘尺寸。`wheel_radius` 与 `wheel_width` 定义两个后驱动轮形状。`wheel_ygap` 调整沿 y 轴轮与底盘之间的间隙，`wheel_zoff` 与 `wheel_xoff` 分别沿 z 轴与 x 轴定位后驱动轮。最后，`caster_xoff` 沿 x 轴定位前万向轮。

接着定义 `base_link`——该 link 将是一个大 box，作为机器人主底盘。在 URDF 中，`link` 元素描述机器人的刚性部件或组件。robot state publisher 利用这些定义确定每个 link 的坐标系，并发布它们之间的变换。

我们还将定义 link 的部分视觉属性，供 Gazebo、Rviz 等工具显示 3D 模型。其中包括描述 link 形状的 `<geometry>`，以及描述颜色的 `<material>`。

在下面的代码块中，使用 `${property}` 语法访问先前定义的机器人常量中的 `base` 属性。还将主底盘材质颜色设为 `Cyan`。注意，这些参数放在 `<visual>` 标签下，因此仅作为视觉参数，不影响碰撞或物理属性。

```
  <!-- Robot Base -->
  <link name="base_link">
    <visual>
      <geometry>
        <box size="${base_length} ${base_width} ${base_height}"/>
      </geometry>
      <material name="Cyan">
        <color rgba="0 1.0 1.0 1.0"/>
      </material>
    </visual>
  </link>
```

接下来定义 `base_footprint` link。`base_footprint` 是虚拟（非物理）link，无尺寸或碰撞区域。其主要用途是让各包确定机器人投影到地面上的中心。例如，Navigation2 用该 link 确定圆形 footprint 的中心，用于避障算法。同样，我们将该 link 设为无尺寸，并确定机器人中心投影到地面平面时的位置。

定义 `base_link` 后，添加 joint 将其与 `base_link` 连接。在 URDF 中，`joint` 元素描述坐标系之间的运动学与动力学属性。此处定义 `fixed` joint，并设置适当偏移，使 `base_footprint` link 位于上述描述的正确位置。记住，我们希望 `base_footprint` 从主底盘中心投影到地面平面，因此沿 z 轴取 `wheel_radius` 与 `wheel_zoff` 之和得到合适位置。

```
  <!-- Robot Footprint -->
  <link name="base_footprint"/>

  <joint name="base_joint" type="fixed">
    <parent link="base_link"/>
    <child link="base_footprint"/>
    <origin xyz="0.0 0.0 ${-(wheel_radius+wheel_zoff)}" rpy="0 0 0"/>
  </joint>
```

现在为机器人添加两个大型驱动轮。为使代码更简洁、避免重复，使用宏定义将以不同参数重复的代码块。宏有三个参数：`prefix` 为 link 与 joint 名称添加前缀；`x_reflect` 与 `y_reflect` 分别允许沿 x、y 轴翻转轮子位置。在宏内还可定义单个轮子的视觉属性。最后定义 `continuous` joint，使轮子可绕轴自由旋转，并在合适位置将轮子连接到 `base_link`。

代码块末尾，通过 `xacro:wheel` 标签实例化两个轮子。注意，参数设置使两个轮子分别位于机器人后部两侧。

```
  <!-- Wheels -->
  <xacro:macro name="wheel" params="prefix x_reflect y_reflect">
    <link name="${prefix}_link">
      <visual>
        <origin xyz="0 0 0" rpy="${pi/2} 0 0"/>
        <geometry>
            <cylinder radius="${wheel_radius}" length="${wheel_width}"/>
        </geometry>
        <material name="Gray">
          <color rgba="0.5 0.5 0.5 1.0"/>
        </material>
      </visual>
    </link>

    <joint name="${prefix}_joint" type="continuous">
      <parent link="base_link"/>
      <child link="${prefix}_link"/>
      <origin xyz="${x_reflect*wheel_xoff} ${y_reflect*(base_width/2+wheel_ygap)} ${-wheel_zoff}" rpy="0 0 0"/>
      <axis xyz="0 1 0"/>
    </joint>
  </xacro:macro>

  <xacro:wheel prefix="drivewhl_l" x_reflect="-1" y_reflect="1" />
  <xacro:wheel prefix="drivewhl_r" x_reflect="-1" y_reflect="-1" />
```

接下来在机器人前部添加万向轮。为简化，将其建模为球体。同样定义轮子几何、材质，以及将其在合适位置连接到 `base_link` 的 joint。

```
  <!-- Caster Wheel -->
  <link name="front_caster">
    <visual>
      <geometry>
        <sphere radius="${(wheel_radius+wheel_zoff-(base_height/2))}"/>
      </geometry>
      <material name="Cyan">
        <color rgba="0 1.0 1.0 1.0"/>
      </material>
    </visual>
  </link>

  <joint name="caster_joint" type="fixed">
    <parent link="base_link"/>
    <child link="front_caster"/>
    <origin xyz="${caster_xoff} 0.0 ${-(base_height/2)}" rpy="0 0 0"/>
  </joint>
```

完成！我们已为简单差速驱动机器人构建了 URDF。下一节将构建包含 URDF 的 ROS 包、启动 robot state publisher，并在 RViz 中可视化机器人。

## 构建与启动（Build and Launch）

> **参见**  
> 本教程 launch 文件改编自官方 [URDF Tutorials for ROS 2](https://github.com/ros/urdf_tutorial/tree/ros2)。

本节先在项目中添加构建所需的依赖。打开项目根目录，在 `package.xml` 中添加以下行（建议放在 `<buildtool_depend>` 标签之后）：

```
<exec_depend>joint_state_publisher</exec_depend>
<exec_depend>joint_state_publisher_gui</exec_depend>
<exec_depend>robot_state_publisher</exec_depend>
<exec_depend>rviz</exec_depend>
<exec_depend>xacro</exec_depend>
```

接下来创建 launch 文件。ROS 2 用 launch 文件启动包所需的节点。在项目根目录创建 `launch` 目录，并在其中创建 `display.launch.py`。下面的 launch 文件启动使用 URDF 发布机器人变换的 robot publisher 节点，并自动启动 RViz 以可视化 URDF 定义的机器人。将以下片段复制到 `display.launch.py`：

```
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.conditions import IfCondition, UnlessCondition
from launch.substitutions import Command, LaunchConfiguration
from launch_ros.actions import Node
from launch_ros.substitutions import FindPackageShare
import os

def generate_launch_description():
    pkg_share = FindPackageShare(package='sam_bot_description').find('sam_bot_description')
    default_model_path = os.path.join(pkg_share, 'src', 'description', 'sam_bot_description.urdf')
    default_rviz_config_path = os.path.join(pkg_share, 'rviz', 'config.rviz')

    robot_state_publisher_node = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        parameters=[{'robot_description': Command(['xacro ', LaunchConfiguration('model')])}]
    )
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
    rviz_node = Node(
        package='rviz2',
        executable='rviz2',
        name='rviz2',
        output='screen',
        arguments=['-d', LaunchConfiguration('rvizconfig')],
    )

    return LaunchDescription([
        DeclareLaunchArgument(name='gui', default_value='True', description='Flag to enable joint_state_publisher_gui'),
        DeclareLaunchArgument(name='model', default_value=default_model_path, description='Absolute path to robot model file'),
        DeclareLaunchArgument(name='rvizconfig', default_value=default_rviz_config_path, description='Absolute path to rviz config file'),
        joint_state_publisher_node,
        joint_state_publisher_gui_node,
        robot_state_publisher_node,
        rviz_node
    ])
```

> **参见**  
> 关于 ROS 2 launch 系统的更多信息，请参阅官方 [ROS 2 Launch System Documentation](https://docs.ros.org/en/rolling/Tutorials/Launch-system.html)。

为简化后续可视化，我们提供了 RViz 配置文件，启动包时将自动加载。该配置以合适设置初始化 RViz，启动后即可查看机器人。在项目根目录创建 `rviz` 目录，并在其下创建 `config.rviz`，内容如下：

```
Panels:
  - Class: rviz_common/Displays
    Help Height: 78
    Name: Displays
    Property Tree Widget:
      Expanded:
        - /Global Options1
        - /Status1
        - /RobotModel1/Links1
        - /TF1
      Splitter Ratio: 0.5
    Tree Height: 557
Visualization Manager:
  Class: ""
  Displays:
    - Alpha: 0.5
      Cell Size: 1
      Class: rviz_default_plugins/Grid
      Color: 160; 160; 164
      Enabled: true
      Name: Grid
    - Alpha: 0.6
      Class: rviz_default_plugins/RobotModel
      Description Topic:
        Depth: 5
        Durability Policy: Volatile
        History Policy: Keep Last
        Reliability Policy: Reliable
        Value: /robot_description
      Enabled: true
      Name: RobotModel
      Visual Enabled: true
    - Class: rviz_default_plugins/TF
      Enabled: true
      Name: TF
      Marker Scale: 0.3
      Show Arrows: true
      Show Axes: true
      Show Names: true
  Enabled: true
  Global Options:
    Background Color: 48; 48; 48
    Fixed Frame: base_link
    Frame Rate: 30
  Name: root
  Tools:
    - Class: rviz_default_plugins/Interact
      Hide Inactive Objects: true
    - Class: rviz_default_plugins/MoveCamera
    - Class: rviz_default_plugins/Select
    - Class: rviz_default_plugins/FocusCamera
    - Class: rviz_default_plugins/Measure
      Line color: 128; 128; 0
  Transformation:
    Current:
      Class: rviz_default_plugins/TF
  Value: true
  Views:
    Current:
      Class: rviz_default_plugins/Orbit
      Name: Current View
      Target Frame: <Fixed Frame>
      Value: Orbit (rviz)
    Saved: ~
```

最后，修改项目根目录的 `CMakeLists.txt`，在包安装过程中包含刚创建的文件。将以下片段添加到 `CMakeLists.txt`（建议放在 `if(BUILD_TESTING)` 行之前）：

```
install(
  DIRECTORY src launch rviz
  DESTINATION share/${PROJECT_NAME}
)
```

现在可以使用 colcon 构建项目。进入项目根目录并执行：

```
colcon build
. install/setup.bash
```

构建成功后，执行以下命令安装 ROS 2 包并启动项目：

```
ros2 launch sam_bot_description display.launch.py
```

ROS 2 将启动 robot publisher 节点，并使用 URDF 启动 RViz。下一节将在 RViz 中查看机器人。

## 使用 RViz 可视化（Visualization using RVIZ）

RViz 是机器人可视化工具，可用 URDF 显示机器人的 3D 模型。按上一节命令成功启动后，RViz 应出现在屏幕上，外观类似下图。你可能需要移动、调整视角以便观察机器人。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/urdf/assets/base_bot_3.png" alt="base-bot_3.png" width="800">

</p>

可见，我们已成功创建简单差速驱动机器人并在 RViz 中可视化。在 RViz 中可视化并非必需，但是验证 URDF 是否正确定义的好步骤，有助于确认 robot state publisher 发布的变换是否正确。

你可能注意到还启动了另一个窗口——这是 joint state publisher 的 GUI。joint state publisher 是另一个 ROS 2 包，发布非 fixed joint 的状态。可通过该 GUI 操纵发布器，joint 的新姿态将反映在 RViz 中。拖动任一轮子的滑块即可旋转对应 joint。可在 RViz 中观察 Joint State Publisher GUI 滑块变化时的效果。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/urdf/assets/base_bot_4.png" alt="base-bot_4.png" width="800">

</p>

> **注意**  
> 对于 Nav2，我们不会过多使用该包；若想了解更多，可参阅官方 [Joint State Publisher Documentation](http://wiki.ros.org/joint_state_publisher)。

此时，你或许可以结束本教程，因为我们已完成创建简单差速驱动机器人 URDF 的目标。robot state publisher 现已发布 URDF 推导出的变换，其他包（如 Nav2）可利用这些变换获取机器人形状与结构信息。但若要在仿真中正确使用 URDF，还需要物理属性，使机器人在物理环境中像真实机器人一样响应。视觉字段仅用于可视化，不用于碰撞，因此机器人会直接穿过障碍物。下一节将在 URDF 中添加这些属性。

## 添加物理属性（Adding Physical Properties）

作为本指南的补充，我们将修改当前 URDF，加入机器人的部分运动学属性。物理仿真器（如 Gazebo）可利用这些信息建模并仿真机器人在虚拟环境中的行为。

首先定义包含项目中使用的几何 primitive 惯性属性的宏。将以下片段放在 URDF 常量部分之后：

```
  <!-- Define inertial property macros  -->
  <xacro:macro name="box_inertia" params="m w h d">
    <inertial>
      <origin xyz="0 0 0" rpy="${pi/2} 0 ${pi/2}"/>
      <mass value="${m}"/>
      <inertia ixx="${(m/12) * (h*h + d*d)}" ixy="0.0" ixz="0.0" iyy="${(m/12) * (w*w + d*d)}" iyz="0.0" izz="${(m/12) * (w*w + h*h)}"/>
    </inertial>
  </xacro:macro>

  <xacro:macro name="cylinder_inertia" params="m r h">
    <inertial>
      <origin xyz="0 0 0" rpy="${pi/2} 0 0" />
      <mass value="${m}"/>
      <inertia ixx="${(m/12) * (3*r*r + h*h)}" ixy = "0" ixz = "0" iyy="${(m/12) * (3*r*r + h*h)}" iyz = "0" izz="${(m/2) * (r*r)}"/>
    </inertial>
  </xacro:macro>

  <xacro:macro name="sphere_inertia" params="m r">
    <inertial>
      <mass value="${m}"/>
      <inertia ixx="${(2/5) * m * (r*r)}" ixy="0.0" ixz="0.0" iyy="${(2/5) * m * (r*r)}" iyz="0.0" izz="${(2/5) * m * (r*r)}"/>
    </inertial>
  </xacro:macro>
```

首先用 `<collision>` 标签为 `base_link` 添加碰撞区域。在 URDF 的 `base_link` 的 `<link name="base_link">` 标签内加入以下片段：

```
    <collision>
      <geometry>
        <box size="${base_length} ${base_width} ${base_height}"/>
      </geometry>
    </collision>
```

还将使用先前定义的 `box_inertia` 宏为 `base_link` 添加惯性属性。  
`robot_state_publisher` 使用的 `kdl_parser` 包不希望在根 link（此处为 `base_link`）上指定惯性属性；为规避此问题，我们将惯性放在 `base_footprint` 中。  
在 URDF 的 `base_footprint` 的 `<link name="base_footprint">` 标签内加入以下片段：

```
     <xacro:box_inertia m="15" w="${base_width}" d="${base_length}" h="${base_height}"/>
```

接下来对轮子宏做同样处理。在 URDF 轮子宏的 `<link name="${prefix}_link">` 标签内加入：

```
      <collision>
        <origin xyz="0 0 0" rpy="${pi/2} 0 0"/>
        <geometry>
          <cylinder radius="${wheel_radius}" length="${wheel_width}"/>
        </geometry>
      </collision>

      <xacro:cylinder_inertia m="0.5" r="${wheel_radius}" h="${wheel_width}"/>
```

最后为球形万向轮添加类似属性。在 URDF 万向轮的 `<link name="front_caster">` 标签内加入：

```
    <collision>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <geometry>
        <sphere radius="${(wheel_radius+wheel_zoff-(base_height/2))}"/>
      </geometry>
    </collision>

    <xacro:sphere_inertia m="0.5" r="${(wheel_radius+wheel_zoff-(base_height/2))}"/>
```

> **注意**  
> 我们没有为 `base_footprint` link 添加惯性或碰撞属性，因为它是虚拟、非物理 link。

构建项目后，用与上一节相同的命令启动 RViz：

```
colcon build
. install/setup.bash
ros2 launch sam_bot_description display.launch.py
```

可在左侧面板 `RobotModel` 下启用 `Collision Enabled` 来验证碰撞区域是否配置正确（关闭 `Visual Enabled` 可能更容易观察）。本教程定义的碰撞区域与视觉属性类似。注意，实际情况未必如此——你可能根据机器人外观选择更简单的碰撞区域。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/urdf/assets/base_bot_5.png" alt="base-bot_5.png" width="800">

</p>

目前先到此为止——要在 Gazebo 中真正开始仿真，还需要配置更多组件。在本系列 setup 指南中我们会回到该项目，最终在仿真章节看到机器人在虚拟环境中运动。当前工作缺少的主要部分是模拟机器人控制器所需的仿真插件。我们将在相应章节介绍并添加到 URDF 中。

## 小结（Conclusion）

以上就是全部内容。本教程中，你已成功为简单差速驱动机器人创建 URDF，并配置了启动 robot publisher 节点、使用 URDF 发布机器人变换的 ROS 2 项目。我们还用 RViz 可视化机器人以验证 URDF 是否正确，并向 URDF 添加了物理属性以准备仿真。

欢迎将本教程作为你自己机器人的模板。记住，主要目标是从 `base_link` 到各 `sensor_frames` 发布正确的变换。配置完成后，即可继续阅读其他 setup 指南。
