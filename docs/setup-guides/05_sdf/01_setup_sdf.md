# 配置 SDF - Gazebo（Setting Up The SDF - Gazebo）

> 原文：[Setting Up The SDF - Gazebo](https://docs.nav2.org/setup_guides/sdf/setup_sdf.html)  
> 所属：[Setup Guide for Gazebo](../01_gazebo.md)

本指南将为一个简单的差速驱动机器人创建 SDF（Simulation Description Format，仿真描述格式）文件，让你获得为 Gazebo 仿真构建 SDF 的实践经验。

> **参见**  
> 本教程完整源代码见 [navigation2_tutorials](https://github.com/ros-navigation/navigation2_tutorials/tree/master/sam_bot_description) 仓库中的 `sam_bot_description` 包。注意，该仓库包含完成本指南全部教程后的完整代码。

## 关于 SDF（About SDF）

SDF 是面向 Gazebo 等仿真器的文件格式，描述仿真环境、模型（包括 link、连接关系及物理仿真元数据）以及相应插件。我们将创建的 SDF 面向现代 Gazebo，但也可选择 Open3D Engine 或 Isaac Sim 等其他仿真器。

我们还可通过以下包将 SDF 与 robot_state_publisher 配合使用。下面教程将演示具体做法。

首先 source ROS 2 安装以设置环境变量：

```
source /opt/ros/<ros2-distro>/setup.bash
```

然后安装 sdformat-urdf 包：

```
sudo apt install ros-$ROS_DISTRO-sdformat-urdf
```

该包包含 C++ 库及 urdf_parser_plugin，用于将 SDFormat XML 转换为 URDF C++ 结构。安装后，即可用 SDFormat XML 代替 URDF XML 作为机器人描述。

> **参见**  
> 若想进一步了解 SDF 与 sdformat_urdf，建议阅读官方 [SDFormat Website](http://sdformat.org/) 与 [sdformat_urdf GitHub repository](https://github.com/ros/sdformat_urdf/tree/rolling/sdformat_urdf)。

## 编写 SDF（Writing the SDF）

目前 SDF 基本上是将 URDF 代码转换为 SDFormat 的副本。当我们开始在后续教程中添加各类插件与传感器时，两种描述之间会出现差异。我们还会加入仿真器所需的物理属性，例如惯性、质量与材质。

以下是 URDF 代码的 SDF 版本：

```
<?xml version="1.0" ?>
<sdf version="1.8" xmlns:xacro="http://ros.org/wiki/xacro">
  <model name='sam_bot' canonical_link='base_link'>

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

    <!-- Define some commonly used inertial properties  -->
    <xacro:macro name="box_inertia" params="m w h d">
      <inertial>
        <pose>0 0 0 ${pi/2} 0 ${pi/2}</pose>
        <mass>${m}</mass>
        <inertia>
          <ixx>${(m/12) * (h*h + d*d)}</ixx>
          <ixy>0.0</ixy>
          <ixz>0.0</ixz>
          <iyy>${(m/12) * (w*w + d*d)}</iyy>
          <iyz>0.0</iyz>
          <izz>${(m/12) * (w*w + h*h)}</izz>
        </inertia>
      </inertial>
    </xacro:macro>

    <xacro:macro name="cylinder_inertia" params="m r h">
      <inertial>
        <pose>0 0 0 ${pi/2} 0 0</pose>
        <mass>${m}</mass>
        <inertia>
          <ixx>${(m/12) * (3*r*r + h*h)}</ixx>
          <ixy>0.0</ixy>
          <ixz>0.0</ixz>
          <iyy>${(m/12) * (3*r*r + h*h)}</iyy>
          <iyz>0.0</iyz>
          <izz>${(m/2) * (r*r)}</izz>
        </inertia>
      </inertial>
    </xacro:macro>

    <xacro:macro name="sphere_inertia" params="m r">
      <inertial>
        <mass>${m}</mass>
        <inertia>
          <ixx>${(2/5) * m * (r*r)}</ixx>
          <ixy>0.0</ixy>
          <ixz>0.0</ixz>
          <iyy>${(2/5) * m * (r*r)}</iyy>
          <iyz>0.0</iyz>
          <izz>${(2/5) * m * (r*r)}</izz>
        </inertia>
      </inertial>
    </xacro:macro>

    <!-- Robot Base -->
    <link name='base_link'>
      <must_be_base_link>true</must_be_base_link>
      <visual name="base_link_visual">
        <geometry>
          <box><size>
            ${base_length} ${base_width} ${base_height}
          </size></box>
        </geometry>
        <material>
          <ambient>0 1 1 1</ambient>
          <diffuse>0 1 1 1</diffuse>
        </material>
      </visual>

      <collision name="base_link_collision">
        <geometry>
          <box><size>
            ${base_length} ${base_width} ${base_height}
          </size></box>
        </geometry>
      </collision>
    </link>

    <!-- Robot Footprint -->
    <link name='base_footprint'>
      <pose relative_to="base_joint"/>
      <xacro:box_inertia m="15" w="${base_width}" d="${base_length}" h="${base_height}"/>
    </link>

    <joint name='base_joint' type='fixed'>
      <parent>base_link</parent>
      <child>base_footprint</child>
      <pose relative_to="base_link">0.0 0.0 ${-(wheel_radius+wheel_zoff)} 0 0 0</pose>
    </joint>

    <!-- Wheels -->
    <xacro:macro name="wheel" params="prefix x_reflect y_reflect">
      <link name="${prefix}_link">
        <pose relative_to="${prefix}_joint"/>

        <visual name="${prefix}_link_visual">
          <pose relative_to="${prefix}_link">0 0 0 ${pi/2} 0 0</pose>
          <geometry>
            <cylinder>
              <radius>${wheel_radius}</radius>
              <length>${wheel_width}</length>
            </cylinder>
          </geometry>
          <material>
            <ambient>0.3 0.3 0.3 1.0</ambient>
            <diffuse>0.7 0.7 0.7 1.0</diffuse>
          </material>
        </visual>

        <collision name="${prefix}_link_collision">
          <pose relative_to="${prefix}_link">0 0 0 ${pi/2} 0 0</pose>
          <geometry>
            <cylinder>
              <radius>${wheel_radius}</radius>
              <length>${wheel_width}</length>
            </cylinder>
          </geometry>
        </collision>

        <xacro:cylinder_inertia m="0.5" r="${wheel_radius}" h="${wheel_width}"/>
      </link>

      <joint name="${prefix}_joint" type="revolute">
        <parent>base_link</parent>
        <child>${prefix}_link</child>
        <pose relative_to="base_link">${x_reflect*wheel_xoff} ${y_reflect*(base_width/2+wheel_ygap)} ${-wheel_zoff} 0 0 0</pose>
        <axis>
          <xyz>0 1 0</xyz>
          <limit>
            <lower>-inf</lower>
            <upper>inf</upper>
          </limit>
        </axis>
      </joint>
    </xacro:macro>

    <xacro:wheel prefix="drivewhl_l" x_reflect="-1" y_reflect="1" />
    <xacro:wheel prefix="drivewhl_r" x_reflect="-1" y_reflect="-1" />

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
      </collision>

      <xacro:sphere_inertia m="0.5" r="${(wheel_radius+wheel_zoff-(base_height/2))}"/>
    </link>

    <joint name="caster_joint" type="fixed">
      <parent>base_link</parent>
      <child>front_caster</child>
      <pose relative_to="base_link">${caster_xoff} 0.0 ${-(base_height/2)} 0 0 0</pose>
    </joint>
  </model>
</sdf>
```

## 构建与启动（Build and Launch）

将 `display.launch.py` 中的 `default_model_path` 改为引用 SDF 描述文件，而非 URDF：

```
default_model_path = os.path.join(pkg_share, 'src', 'description', 'sam_bot_description.sdf')
```

然后构建、source 包并启动 `display.launch.py`：

```
colcon build --symlink-install
source install/setup.bash
ros2 launch sam_bot_description display.launch.py
```

> **注意**  
> 你可能会看到类似 `[kdl_parser]: The root link base_link has an inertia specified in the URDF, but KDL does not support a root link with an inertia. As a workaround, you can add an extra dummy link to your URDF.` 的警告。该警告可安全忽略，它只是 SDF 转 URDF 过程中的一个特性。

<p align="center">

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/urdf/assets/base_bot_3.png" alt="base-bot_3.png" width="800">

</p>

## 小结（Conclusion）

以上就是全部内容。本教程中，你已成功为简单差速驱动机器人创建 SDF，并配置了启动 robot publisher 节点、使用 SDF 发布机器人变换的 ROS 2 项目。我们还用 RViz 可视化机器人以验证 SDF 是否正确。
