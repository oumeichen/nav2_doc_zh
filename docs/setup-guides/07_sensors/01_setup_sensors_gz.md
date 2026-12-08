# 配置传感器 — Gazebo

> 原文：[Setting Up Sensors - Gazebo](https://docs.nav2.org/setup_guides/sensors/setup_sensors_gz.html)  
> 所属：[Setup Guides](../index.md)

本指南将讨论传感器对机器人安全导航的重要性，以及如何为 Nav2 配置传感器。教程前半部分将简要介绍 Nav2 中常用的传感器及常见传感器消息类型。随后，我们会在先前搭建的仿真机器人 `sam_bot` 上添加基础传感器配置，并通过 RViz 可视化 `sam_bot` 的仿真传感器消息以完成验证。

传感器配置完成后，其读数可用于 mapping、localization 与 perception 等任务。本指南后半部分将先说明 mapping 与 localization 如何利用传感器数据；然后介绍 Nav2 的 `nav2_costmap_2d` 包——它生成 costmap，供 Nav2 路径规划使用。我们将为该包设置基础配置参数，使其正确接收来自 `sam_bot` 的传感器信息，并在 RViz 中可视化生成的 costmap 以验证数据接收是否正常。

## 传感器简介

移动机器人配备多种传感器，用于感知环境。这些传感器获取的信息可用于构建与维护环境地图、在地图上定位机器人，以及检测环境中的障碍物。这些任务对于在动态环境中安全、高效地导航至关重要。

常用传感器包括 lidar、radar、RGB camera、depth camera、IMU 和 GPS。为统一各厂商传感器的消息格式并便于互操作，ROS 提供了 `sensor_msgs` 包，定义通用传感器接口。只要遵循 `sensor_msgs` 中的标准格式，用户即可选用任意厂商的传感器。下一小节将介绍导航中常用的几种消息类型：`sensor_msgs/LaserScan`、`sensor_msgs/PointCloud2`、`sensor_msgs/Range` 和 `sensor_msgs/Image`。

除 `sensor_msgs` 外，还应了解 `radar_msgs` 与 `vision_msgs` 标准接口。`radar_msgs` 定义 radar 专用传感器的消息；`vision_msgs` 定义计算机视觉相关消息，如 object detection、segmentation 及其他机器学习模型。该包支持的消息包括 `vision_msgs/Classification2D`、`vision_msgs/Classification3D`、`vision_msgs/Detection2D`、`vision_msgs/Detection3D` 等。

> **参见**  
> 更多信息请参阅 [sensor_msgs](http://wiki.ros.org/sensor_msgs)、[radar_msgs](http://wiki.ros.org/radar_msgs) 和 [vision_msgs](http://wiki.ros.org/vision_msgs) 的 API 文档。

物理机器人的传感器通常已有对应的 ROS driver（例如连接传感器、填充消息并发布的 ROS 节点），并遵循 `sensor_msgs` 中的标准接口。`sensor_msgs` 使你能方便地使用不同厂商的多种传感器；Nav2 等通用软件包可读取这些标准化消息，独立于具体传感器硬件执行任务。在 `sam_bot` 等仿真机器人上，Gazebo 的 sensor plugin 同样按 `sensor_msgs` 发布信息。

### 常见传感器消息

本节介绍配置 Nav2 时可能遇到的几种常见 `sensor_msgs` 类型。每种传感器将给出简要说明、Gazebo 仿真截图，以及 RViz 中对应传感器读数的可视化效果。

> **注意**  
> 除下列类型外，`sensor_msgs` 还有其他消息类型。完整列表及定义见 [sensor_msgs 文档](http://wiki.ros.org/sensor_msgs)。

#### sensor_msgs/LaserScan

该消息表示平面 laser range-finder 的一次扫描。`slam_toolbox` 与 `nav2_amcl` 将其用于 localization 与 mapping；`nav2_costmap_2d` 则用于 perception。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/sensor_laserscan.png" alt="sensor_laserscan.png" width="800">

#### sensor_msgs/PointCloud2

该消息保存一组 3D 点，以及每个点的可选附加信息。数据可来自 3D lidar、2D lidar、depth camera 等。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/sensor_pointcloud2.png" alt="sensor_pointcloud2.png" width="800">

#### sensor_msgs/Range

该消息表示 active ranger 的单次测距读数：传感器发射能量，并沿弧段报告一个有效距离。sonar、IR sensor 或 1D range finder 等传感器常使用此消息。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/sensor_range.png" alt="sensor_range.png" width="800">

#### sensor_msgs/Image

该消息表示 RGB 或 depth camera 的传感器读数，对应 RGB 或 range 值。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/sensor_image.png" alt="sensor_image.png" width="800">

## 使用 Gazebo 仿真传感器

为更好地理解如何在仿真机器人上配置传感器，我们将在先前教程基础上，为 `sam_bot` 安装传感器。与上一教程用 Gazebo plugin 为 `sam_bot` 添加 odometry 传感器类似，此处同样使用 Gazebo plugin 仿真 lidar 与 depth camera。若使用真实机器人，大部分步骤（如 URDF frame 配置）仍然必要；保留 Gazebo plugin 配置也便于后续仿真使用。

要跟进本节内容，请确保已正确安装 Gazebo。可参考上一教程的 [Setup and Prerequisites](https://docs.nav2.org/setup_guides/odom/setup_odom_gz.html#setup-and-prerequisites) 完成 Gazebo 配置。

### 向 URDF 或 SDF 添加 Gazebo Plugin

首先为 `sam_bot` 添加 lidar 传感器。在 URDF 中，于 `</robot>` 标签前粘贴以下内容，添加 lidar 的 link 与 joint：

```
<link name="lidar_link">
  <inertial>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <mass value="0.125"/>
    <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.001" />
  </inertial>

  <collision>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry>
      <cylinder radius="0.0508" length="0.055"/>
    </geometry>
  </collision>

  <visual>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry>
      <cylinder radius="0.0508" length="0.055"/>
    </geometry>
  </visual>
</link>

<joint name="lidar_joint" type="fixed">
  <parent link="base_link"/>
  <child link="lidar_link"/>
  <origin xyz="0 0 0.12" rpy="0 0 0"/>
</joint>

```

在 SDF 中，于 `</model>` 行前添加以下内容，包含 lidar 的 link、joint 及 Gazebo 专用传感器信息：

```
<joint name="lidar_joint" type="fixed">
  <parent>base_link</parent>
  <child>lidar_link</child>
  <pose relative_to="base_link">0.0 0.0 0.12 0 0 0</pose>
</joint>

<link name='lidar_link'>
  <pose relative_to="lidar_joint"/>
  <visual name="lidar_link_visual">
    <geometry>
      <cylinder>
        <radius>0.0508</radius>
        <length>0.055</length>
      </cylinder>
    </geometry>
  </visual>

  <collision name="lidar_link_collision">
    <geometry>
      <cylinder>
        <radius>0.0508</radius>
        <length>0.055</length>
      </cylinder>
    </geometry>
  </collision>

  <xacro:cylinder_inertia m="0.125" r="0.0508" h="0.055"/>

  <sensor name="lidar" type="gpu_lidar">
    <always_on>true</always_on>
    <visualize>true</visualize>
    <update_rate>5</update_rate>
    <topic>scan</topic>
    <gz_frame_id>lidar_link</gz_frame_id>
    <lidar>
      <scan>
        <horizontal>
          <samples>360</samples>
          <resolution>1.000000</resolution>
          <min_angle>0.000000</min_angle>
          <max_angle>6.280000</max_angle>
        </horizontal>
      </scan>
      <range>
        <min>0.120000</min>
        <max>3.5</max>
        <resolution>0.015000</resolution>
      </range>
      <noise>
        <type>gaussian</type>
        <mean>0.0</mean>
        <stddev>0.01</stddev>
      </noise>
    </lidar>
  </sensor>
</link>

```

上述代码为 `lidar_link` 设置了仿真 lidar 的 scan 与 range 属性，并将 `/scan` 设为发布 `sensor_msgs/LaserScan` 消息的 topic。

接下来为 `sam_bot` 添加 depth camera。在 URDF 中，于 lidar 传感器的 `</joint>` 标签后粘贴以下内容，添加 camera 的 link 与 joint：

```
<link name="camera_link">
  <visual>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry>
      <box size="0.015 0.130 0.022"/>
    </geometry>
  </visual>

  <collision>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry>
      <box size="0.015 0.130 0.022"/>
    </geometry>
  </collision>

  <inertial>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <mass value="0.035"/>
    <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.001" />
  </inertial>
</link>

<joint name="camera_joint" type="fixed">
  <parent link="base_link"/>
  <child link="camera_link"/>
  <origin xyz="0.215 0 0.05" rpy="0 0 0"/>
</joint>

```

在 SDF 中，于 lidar 传感器的 `</link>` 标签后粘贴以下内容，添加 camera 的 link、joint 及 Gazebo 专用传感器信息：

```
<joint name="camera_joint" type="fixed">
  <parent>base_link</parent>
  <child>camera_link</child>
  <pose relative_to="base_link">0.215 0 0.05 0 0 0</pose>
</joint>

<link name='camera_link'>
  <pose relative_to="camera_joint"/>
  <visual name="camera_link_visual">
    <geometry>
      <box><size>
        0.015 0.130 0.0222
      </size></box>
    </geometry>
  </visual>

  <collision name="camera_link_collision">
    <geometry>
      <box><size>
        0.015 0.130 0.0222
      </size></box>
    </geometry>
  </collision>

  <xacro:box_inertia m="0.035" w="0.015" d="0.130" h="0.0222"/>

  <sensor name="depth_camera" type="rgbd_camera">
    <always_on>true</always_on>
    <visualize>true</visualize>
    <update_rate>5.0</update_rate>
    <topic>depth_camera</topic>
    <gz_frame_id>camera_link</gz_frame_id>
    <camera>
      <horizontal_fov>1.047198</horizontal_fov>
      <image>
        <width>640</width>
        <height>480</height>
      </image>
      <clip>
        <near>0.05</near>
        <far>3</far>
      </clip>
    </camera>
    <baseline>0.2</baseline>
    <pointCloudCutoff>0.5</pointCloudCutoff>
    <pointCloudCutoffMax>3.0</pointCloudCutoffMax>
    <distortionK1>0</distortionK1>
    <distortionK2>0</distortionK2>
    <distortionK3>0</distortionK3>
    <distortionT1>0</distortionT1>
    <distortionT2>0</distortionT2>
    <CxPrime>0</CxPrime>
    <Cx>0</Cx>
    <Cy>0</Cy>
    <focalLength>0</focalLength>
    <hackBaseline>0</hackBaseline>
  </sensor>
</link>

```

上述代码为 `camera_link` 设置了仿真 depth camera 的属性，并配置传感器分别向 `/depth_camera/image_raw` 与 `/depth_camera/points` topic 发布 `sensor_msgs/Image` 和 `sensor_msgs/PointCloud2` 消息。

### 更新 Bridge 配置

还需将必要的传感器 topic 从 Gazebo bridge 到 ROS。在 `bridge_config.yaml` 中添加：

```
- ros_topic_name: "/scan"
  gz_topic_name: "/scan"
  ros_type_name: "sensor_msgs/msg/LaserScan"
  gz_type_name: "gz.msgs.LaserScan"
  direction: GZ_TO_ROS

- ros_topic_name: "/scan/points"
  gz_topic_name: "/scan/points"
  ros_type_name: "sensor_msgs/msg/PointCloud2"
  gz_type_name: "gz.msgs.PointCloudPacked"
  direction: GZ_TO_ROS

- ros_topic_name: "/depth_camera/camera_info"
  gz_topic_name: "/depth_camera/camera_info"
  ros_type_name: "sensor_msgs/msg/CameraInfo"
  gz_type_name: "gz.msgs.CameraInfo"
  direction: GZ_TO_ROS

- ros_topic_name: "/depth_camera/points"
  gz_topic_name: "/depth_camera/points"
  ros_type_name: "sensor_msgs/msg/PointCloud2"
  gz_type_name: "gz.msgs.PointCloudPacked"
  direction: GZ_TO_ROS

- ros_topic_name: "/depth_camera/image_raw"
  gz_topic_name: "/depth_camera/image"
  ros_type_name: "sensor_msgs/msg/Image"
  gz_type_name: "gz.msgs.Image"
  direction: GZ_TO_ROS

```

### 构建、运行与验证

现在可以构建并运行项目。进入项目根目录，执行：

```
colcon build
. install/setup.bash
ros2 launch sam_bot_description display.launch.py

```

RViz 与 Gazebo 将同时启动，`sam_bot` 会出现在两者中。Gazebo 窗口应加载我们创建的世界，并 spawn `sam_bot`。此时应能看到带 360° lidar 与 depth camera 的 `sam_bot`，如下图所示。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/gazebo_sensors.png" alt="gazebo_sensors.png" width="800">

在 RViz 窗口中，可验证传感器模型是否正确，以及新增传感器的 transform 是否正确：

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/rviz_sensors.png" alt="rviz_sensors.png" width="800">

还可在 RViz 中可视化传感器读数。要可视化 `/scan` topic 上发布的 `sensor_msgs/LaserScan` 消息，点击 RViz 窗口底部的 Add 按钮，进入 `By topic` 标签页，选择 `/scan` 下的 `LaserScan` 选项，如下所示。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/add_topic_laserscan.png" alt="add_topic_laserscan.png" width="800">

接着，将 RViz 中的 `Reliability Policy` 设为 `Best Effort`，并将 `size` 设为 0.1 以便更清晰地查看点。应能看到如下可视化的 `LaserScan` 检测结果，对应 Gazebo 世界中添加的 cube 与 sphere。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/demo_laserscan_rviz.png" alt="demo_laserscan_rviz.png" width="800">

要可视化 `sensor_msgs/Image` 与 `sensor_msgs/PointCloud2`，对 `/depth_camera/image_raw` 与 `/depth_camera/points` topic 执行相同操作：

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/add_topic_image_pointcloud2.png" alt="add_topic_image_pointcloud2.png" width="800">

在 RViz 中添加 `/depth_camera/image_raw` topic 后，将 `Reliability Policy` 设为 `Best Effort`。此时应在 RViz 左下角 image 窗口中看到 cube，如下所示。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/demo_image_rviz.png" alt="demo_image_rviz.png" width="800">

还应能看到 `sensor_msgs/PointCloud2`，如下所示。

<img src="https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/assets/pointcloud2_data.png" alt="pointcloud2_data.png" width="800">

## 小结

在本节机器人配置指南中，我们讨论了 Nav2 中常见传感器消息类型，它们为不同厂商传感器统一了消息格式。我们还说明了如何使用 Gazebo 为仿真机器人添加传感器，以及如何通过 RViz 验证传感器工作正常。
