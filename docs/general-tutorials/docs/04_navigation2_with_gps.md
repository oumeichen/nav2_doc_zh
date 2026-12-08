# 使用 GPS 定位进行导航

> 原文：[Navigating using GPS Localization](https://docs.nav2.org/tutorials/docs/navigation2_with_gps.html)  
> 所属：[General Tutorials](../index.md)

[▶ 观看视频](https://www.youtube.com/watch?v=R_5HW1TUDQk)

## 概述

本教程展示如何搭建以 GPS 传感器作为全局定位来源的定位系统，使用 robot_localization（RL）进行传感器融合，以及如何使用 Nav2 跟随 GPS 航点。本文由 [Kiwibot](https://www.kiwibot.com/) 的 Pedro Gonzalez 撰写。

## 环境要求

假设已安装或本地构建 ROS 2 与 Nav2 相关软件包。此外，你还需要安装 robot_localization 与 mapviz：

```
source /opt/ros/<ros2-distro>/setup.bash
sudo apt install ros-$ROS_DISTRO-nav2-minimal-tb3*
sudo apt install ros-$ROS_DISTRO-robot-localization
sudo apt install ros-$ROS_DISTRO-mapviz
sudo apt install ros-$ROS_DISTRO-mapviz-plugins
sudo apt install ros-$ROS_DISTRO-tile-map
sudo apt install ros-$ROS_DISTRO-teleop-twist-keyboard
```

若部分软件包无法通过 apt 安装，请前往对应项目从源码构建。

本教程代码托管于 [nav2_gps_waypoint_follower_demo](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo)。虽然我们会介绍最重要的配置步骤，但强烈建议你在搭建开发环境时克隆并构建该软件包。该 demo 在 ROS 2 Iron 及更新版本中可用。

若你尚未执行先前教程或 Nav2 demo，可能还需要安装 gazebo 与 turtlebot3 仿真。更多信息见 Nav2 Getting Started 页面。

## GPS 定位概述

GPS（Global Positioning System，全球定位系统），或更广义的 GNSS（Global Navigation Satellite System，全球导航卫星系统），是一种依赖卫星向接收机提供地球表面位置估计的技术。这些卫星在约 20,000 km 高度轨道上运行，通过射频持续广播时间信号；当卫星处于视线范围内时，接收机会捕获这些信号，并通过三边测量估计纬度、经度与海拔。

常见 GPS 设备使用 [WGS84 标准](https://en.wikipedia.org/wiki/World_Geodetic_System)计算位置。该标准定义了一个笛卡尔坐标系，原点位于地球质心，`z` 轴指向北极，`x` 轴指向本初子午线，如下图所示。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/assets/wgs_84_reference_frame.svg" alt="WGS_84_reference_frame.svg" width="800">

</p>

然而，对于描述地球表面或近地表物体的运动以及环境表示，该参考系并不实用：想象你的机器人在足球场上，需要从一端的某个位置移动到另一端，导航任务可能类似：

“从 X=4789.413km, Y=177.511km, z=4194.292km 前往 X=4789.475km, Y=177.553km, z=4194.22km”

此外，若机器人装有 2D 激光雷达，你也需要把其数据变换到该参考系。更合理的做法是建立局部参考系，让机器人执行“向前 100 米”，并让传感器数据据此填充环境表示，对吧？

为此，大地测量学提出了多种用于相对地球表面定位的平面投影系统。其中之一是 [UTM 坐标系](https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system)。它假设地球为椭球体，并将其划分为 60 个经度带，每个带宽 6 度。每个带表示椭球面在平行于其中央子午线的割线圆柱上的投影；随后每个带再按纬度划分为 20 个纬度带，每个带宽 8 度，形成局部网格区，位置以相对该带原点的平面坐标表示。下图展示南美洲的网格区。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/assets/south_americ_utm_zones.png" alt="South-America-UTM-zones.png" width="800">

</p>

[robot_localization](http://docs.ros.org/en/noetic/api/robot_localization/html/index.html) 使用该投影系统将 WGS84 参考系中的 GPS 测量转换为笛卡尔坐标系，原点位于 GPS 所在网格区的原点。这通过 [navsat_transform 节点](http://docs.ros.org/en/jade/api/robot_localization/html/navsat_transform_node.html)实现。该节点遵循 [REP 103](https://www.ros.org/reps/rep-0103.html) 中的 ENU 约定，即 `utm` 坐标系的 `+x` 轴指向东，`+y` 指向北，`+z` 指向上。

在现实世界中，GPS 传感器可能很 noisy：独立 GPS 在理想条件下精度约为 1–2 米，最差可达 10 米，且当 GPS 捕获到的卫星数量变化时，位置会频繁跳变，这会显著降低导航质量。存在多种定位增强技术来降低 GPS 测量误差，其中最常见的是 [RTK](https://en.wikipedia.org/wiki/Real-time_kinematic_positioning)（Real Time Kinematic Positioning，实时动态定位），可将接收机精度降至 1 cm。若应用对精度敏感，强烈推荐该技术；不过这需要部署第二个固定 GPS 作为 base station。美国与欧洲大部分地区已有可免费使用的公共 base station 可供连接。关于 RTK 及入门方法，可阅读 [此处](https://learn.sparkfun.com/tutorials/setting-up-a-rover-base-rtk-system)。本教程假设机器人 GPS 能提供准确且平滑的位置估计。

此外，要完整描述机器人定位，还需要知道其 heading。然而独立 GPS 传感器不提供 orientation 测量，只提供 position 测量。本教程中，“绝对 heading”指相对于基本方向（例如东）的 yaw 测量；相对 heading 则相对于机器人当前朝向或其他无法直接映射到基本方向的参考。

使用 robot_localization 配合 GPS 时，测量绝对 orientation 是必需的。获取绝对 orientation 数据有多种策略，例如带 magnetometer 的 IMU、双 GPS 系统，或在已知地图上的匹配技术；本教程假设机器人配备 IMU，且能按 ENU 约定准确测量绝对 orientation，即朝东时 yaw 为 0，朝北时为 +90 度。

尽管有上述假设，现实中安装在真实机器人上的商用 IMU 往往无法提供准确的绝对 heading 测量，原因包括：

- 可能没有 magnetometer。
- 难以标定：户外机器人通常体积大、重量重，想象让一台自主拖拉机在空中做“8 字”动作。
- 机器人可能是 magnetometer 的巨大电磁噪声源：电机充满永磁体，可能消耗数安培电流，对传感器造成显著干扰。

因此，在具体应用中，你应根据所需行为与定位质量，决定如何估计绝对 heading。若使用无法相对基本方向提供准确 heading 的 IMU，机器人可能需要先移动一段“初始化舞蹈”来让滤波器收敛到正确 heading。若使用双 GPS 或 3D 建图系统叠加，初始 heading 通常已经较好。

就本教程而言，我们建模一个使用 IMU 且已具备绝对 orientation 的成熟系统，但在实际系统中，上述技术（或其他技术）可对其进行增强或替代。

## 教程步骤

### 0 - 设置 Gazebo 世界

要使用 GPS 导航，首先需要创建一个带 GPS 传感器的户外 Gazebo 世界。本教程使用 [Sonoma Raceway](https://app.gazebosim.org/OpenRobotics/fuel/models/Sonoma%20Raceway)，因为它与真实位置对齐。示例 [world](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/worlds/tb3_sonoma_raceway.sdf.xacro) 使用 Gazebo 的 navsat 与 spherical coordinates 插件，在设定的地理原点附近创建局部切平面，并为世界中每个点提供纬度、经度与海拔坐标：

```
<!-- Navsat plugin >
<plugin
  filename="gz-sim-navsat-system"
  name="gz::sim::systems::NavSat">
</plugin>

...

<spherical_coordinates>
  <surface_model>EARTH_WGS84</surface_model>
  <world_frame_orientation>ENU</world_frame_orientation>
  <latitude_deg>38.161479</latitude_deg>
  <longitude_deg>-122.454630</longitude_deg>
  <elevation>0</elevation>
  <heading_deg>0</heading_deg>
</spherical_coordinates>
```

要从 Gazebo 获取 GPS 读数，还需要修改 turtlebot3 的 xacro 与 urdf。最终文件见 [nav2_minimal_turtlebot_simulation 仓库](https://github.com/ros-navigation/nav2_minimal_turtlebot_simulation/blob/main/nav2_minimal_tb3_sim/urdf)，它在 topic `/gps/fix` 上输出 `NavSatFix` 消息。

xacro 文件 `gz_waffle_gps.sdf.xacro` 的改动是加入包含 navsat 传感器的 `gps_link`，并创建相对 `base_link` 发布 static transform 的 joint：

```
<link name="gps_link">
  <sensor name="navsat" type="navsat">
    <always_on>true</always_on>
    <update_rate>1</update_rate>
    <topic>$(arg namespace)/gps/fix</topic>
    <gz_frame_id>gps_link</gz_frame_id>
    <navsat>
      <position_sensing>
        <horizontal>
          <noise type="gaussian">
            <mean>0.0</mean>
            <stddev>0.0</stddev>
          </noise>
        </horizontal>
        <vertical>
          <noise type="gaussian">
            <mean>0.0</mean>
            <stddev>0.0</stddev>
          </noise>
        </vertical>
      </position_sensing>
    </navsat>
  </sensor>
</link>
```

此外，需要在 urdf 文件 `turtlebot3_waffle_gps.urdf` 中再次定义 joint：

```
 <joint name="gps_joint" type="fixed">
  <parent link="base_link"/>
  <child link="gps_link"/>
  <origin xyz="-0.05 0 0.05" rpy="0 0 0"/>
</joint>
<link name="gps_link"/>
```

你还需要在 gazebo 到 ros 的 bridge 文件中包含 gps topic。示例见 [nav2_minimal_turtlebot_simulation](https://github.com/ros-navigation/nav2_minimal_turtlebot_simulation/blob/main/nav2_minimal_tb3_sim/config/turtlebot3_waffle_gps_bridge.yaml) 仓库中的 `turtlebot3_waffle_gps_bridge.yaml`：

```
# replace navsat_bridge - check gz topic name
- topic_name: "gps/fix"
  ros_type_name: "sensor_msgs/msg/NavSatFix"
  gz_type_name: "gz.msgs.NavSat"
  direction: GZ_TO_ROS
```

构建 `nav2_gps_waypoint_follower_demo` 软件包，source 工作空间，并通过以下命令测试 Gazebo 世界是否正确配置：

```
ros2 launch nav2_gps_waypoint_follower_demo gazebo_gps_world.launch.py
```

Turtlebot waffle 应出现在 Sonoma Raceway 世界中。你也可以 echo `/gps/fix` topic，确认机器人确实在产生 GPS 测量。

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/assets/gazebo_sonoma_raceway.png" alt="gazebo_sonoma_raceway.png" width="800">

</p>

### 1 - 设置 GPS 定位系统

仿真（或真实机器人）运行后，即可搭建定位系统。请记住，Nav2 使用 `map` -> `odom` -> `base_link` -> `[sensor frames]` 的 `tf` 链；全局定位（`map` -> `odom`）通常由 `amcl` 提供，而 `odom` -> `base_link` 通常由用户的 odometry 系统（轮式 odometry、visual odometry 等）提供。

本教程中，机器人上的 GPS 传感器将替代 `amcl` 提供全局定位。虽然你可以构建自定义模块，接收 GPS 与 IMU 的 `NavSatFix` 与 `Imu` 消息，并通过平面投影输出 `map` 与 `odom` 之间的 `tf`，但 Nav2 的 GPS waypoint follower 目前使用 robot_localization 将 GPS 目标转换为笛卡尔目标，因此应激活 [navsat_transform_node](http://docs.ros.org/en/jade/api/robot_localization/html/navsat_transform_node.html)。此外，`robot_localization` 提供可重配置的状态估计节点，使用 Kalman Filter 融合多源数据，这也是使用它的另一个原因。

我们将设置一个 Extended Kalman Filter 用于局部 odometry，融合轮式 odometry 与 IMU 数据；第二个用于全局定位，融合局部笛卡尔转换后的 GPS 坐标、轮式 odometry 与 IMU 数据；以及一个 navsat_transform 节点，将 GPS 数据输出为笛卡尔 odometry 消息。这是使用 GPS 数据时 robot_localization 的常见配置，更多细节见 [RL 文档](http://docs.ros.org/en/jade/api/robot_localization/html/integrating_gps.html)。

为此提供了 [配置文件](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/config/dual_ekf_navsat_params.yaml) 与 [launch 文件](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/launch/dual_ekf_navsat.launch.py)。继续之前，你可能需要花些时间理解这两个文件及其配置内容。下面介绍各节点最相关的设置。

#### 局部 Odometry

局部 odometry 由 `ekf_filter_node_odom` 提供，它发布 `odom` 与 `base_footprint` 之间的变换；`base_footprint` 是 Gazebo 中 turtlebot diff drive 插件的 base frame。robot state publisher 提供 `base_footprint` 与 `base_link` 之间的 static transform，但请根据你的配置在 RL 中正确设置 base frame。注意 EKF 被设置为 2D 模式，因为 Nav2 的 costmap 环境表示是二维的，多个 layer 依赖 `base_link` frame 与其 global frame 处于同一平面，高度相关参数才有意义。这由以下参数体现：

```
ekf_filter_node_odom:
  ros__parameters:
    two_d_mode: true
    publish_tf: true

    base_link_frame: base_footprint
    world_frame: odom
```

根据 [REP 105](https://www.ros.org/reps/rep-0105.html)，机器人在 `odom` frame 中的位置必须随时间连续。因此在该滤波器中，我们仅融合机器人轮子在 `/odom` 上发布的速度，以及 IMU 在 `/imu` 上发布的 heading：

```
odom0: odom
odom0_config: [false, false, false,
              false, false, false,
              true,  true,  true,
              false, false, true,
              false, false, false]

imu0: imu/data
imu0_config: [false, false, false,
              false,  false,  true,
              false, false, false,
              false,  false,  false,
              false,  false,  false]
```

#### 全局 Odometry

全局 odometry 由 `ekf_filter_node_map` 提供，它发布 `map` 与 `base_footprint` 之间的变换。该 EKF 同样设置为 2D 模式。除 IMU 与轮式 odometry 数据外，该滤波器还接收 `navsat_transform` 节点在 `/odometry/gps` 上发布的 GPS odometry 输出：

```
ekf_filter_node_map:
  ros__parameters:
    two_d_mode: true
    publish_tf: true

    base_link_frame: base_footprint
    world_frame: map

    odom1: odometry/gps
    odom1_config: [true,  true,  false,
                  false, false, false,
                  false, false, false,
                  false, false, false,
                  false, false, false]
```

#### Navsat Transform

navsat transform 输出 GPS 在 `map` frame 中的位置 odometry，供上述全局 EKF 使用。它提供 `datum` 参数来设置 `map` 原点的 GPS 坐标与 heading；若未声明，会自动设为收到的第一个有效 `NavSatFix` 消息的坐标，也可在运行时通过 `/datum` service 修改。

本教程采用自动 `datum` 初始化，因为环境中没有以笛卡尔坐标存储的信息（静态地图、语义导航航点、3D 点云地图等）；若你的应用存在此类信息，可固定 `datum`，使给定 GPS 坐标对在参考系中始终对应相同笛卡尔坐标。

该节点还提供 `yaw_offset` 参数，用于补偿 IMU 绝对 yaw 测量相对东向的已知误差。由于 Gazebo 的 IMU 遵循 ENU 约定，本教程中设为 `0`；若你事先知道数据存在固定偏移，可修改该值。

`navsat_transform` 节点的完整配置如下：

```
navsat_transform:
  ros__parameters:
    frequency: 30.0
    delay: 3.0
    magnetic_declination_radians: 0.0
    yaw_offset: 0.0
    zero_altitude: true
    broadcast_cartesian_transform: true
    publish_filtered_gps: true
    use_odometry_yaw: true
    wait_for_datum: false
    # datum: [38.161491, -122.4546443, 0.0] # pre-set datum if needed, [lat, lon, yaw]
```

#### 定位测试

作为 sanity check，在 Gazebo 仍在运行时启动 RL 的 launch 文件：

```
ros2 launch nav2_gps_waypoint_follower_demo dual_ekf_navsat.launch.py
```

在另一个终端中，使用仓库内预构建的 [config 文件](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/config/gps_wpf_demo.mvc) 启动 mapviz。mapviz 上可视化卫星地图有多种选项：

- **Stadiamaps**：需要 API key，见 [获取 Stadiamaps API key](https://docs.stadiamaps.com/static-maps/)。按如下方式修改 config 文件：

```
- type: mapviz_plugins/tile_map
  name: new display
  config:
    visible: true
    collapsed: false
    custom_sources:
      - base_url: https://tiles.stadiamaps.com/tiles/alidade_satellite/{level}/{x}/{y}.png?api_key=api_key
        max_zoom: 15
        name: Stadia
        type: wmts
    bing_api_key: ""
    source: Stadia (alidade_satellite)
```

- 若对本地托管地图感兴趣，见 [Local tile_map imagery](https://swri-robotics.github.io/mapviz/guides/local_tile_map_imagery/)

```
ros2 launch nav2_gps_waypoint_follower_demo mapviz.launch.py
```

正确设置 API key 后，你应看到如下窗口：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/assets/mapviz_init.png" alt="mapviz_init.png" width="800">

</p>

最后运行 teleop twist keyboard 节点，遥控仿真 Turtlebot：

```
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args --param stamped:=True
```

当一切运行后，开始遥控 Turtlebot 并检查：

- 当机器人朝东（默认初始 heading）并向前移动时，`base_link` frame（绿色箭头）应持续向东移动，与原始 GPS 测量（蓝点）一致。
- 整体运动一致，不仅限于朝东时；即 GPS 测量与机器人 heading、运动方向一致，且与机器人在世界中的位置一致（例如，当机器人朝终点线移动时，mapviz 中的 GPS 测量也应如此）。

下方 gif 展示你应看到的效果：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/assets/localization_check.gif" alt="localization_check.gif" width="800">

</p>

真实机器人上的传感器可能不如 Gazebo 准确，尤其是 GPS 与 IMU 的绝对 heading 测量。为缓解此问题，可利用 robot_localization 的 EKF 来补充传感器能力：

- 若 IMU 无法准确提供绝对 yaw 测量，可考虑将其输入 RL 的 `differential` 参数设为 `true`。这样滤波器仅融合 orientation 变化，并通过内部运动模型推导绝对值，根据位置变化差分估计机器人 heading（例如，若轮式 odometry 显示机器人以 1 m/s 前进，而 GPS 显示向北移动 1 米，则机器人应朝北）。若如此，在机器人移动一段距离前，你不会获得准确的绝对 heading；若应用不允许这样做，请考虑增加能准确测量绝对 heading 的其他传感器，例如双 GPS 系统。
- 若 GPS noisy 但你有其他可信 odometry 源（如轮式 odometry、visual odometry），可调整传感器与过程噪声协方差，使滤波器更“信任”某一数据源或其内部状态估计。适当调优的滤波器应能在一定程度上拒绝错误 GPS 测量。

### 2 - 设置导航系统

定位系统运行后，即可设置 Nav2。由于 RL 已提供 `tf` 树，我们无需启动 `amcl`，因此可从 params 文件中移除其参数，且不启动 Nav2 的 localization launch 文件。

global costmap 有三种主要配置方式：

- **Rolling（本教程使用）**：户外环境可能很大，用单个 costmap 表示可能不现实。因此本教程使用 rolling global costmap，其尺寸足够容纳连续航点对。此时你可以选择是否使用 static layer；若使用，请确保固定 navsat_transform 的 `datum`，使 GPS 坐标在地图上始终具有相同笛卡尔表示。

```
global_costmap:
  global_costmap:
    ros__parameters:
      ...
      rolling_window: True
      width: 50
      height: 50
```

- **由静态地图决定尺寸与位置**：也可保持 Nav2 默认配置，通过添加 static layer 并使用 `map_server`，让 global costmap 的尺寸与位置由预建地图决定。此时也需确保 `datum` 与地图原点一致。

```
global_costmap:
  global_costmap:
    ros__parameters:
      ...
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
```

- **固定位置与尺寸**：根据应用，你仍可使用固定 global costmap，若已知受限运行环境，只需确保其覆盖机器人可能访问的所有位置。此时需在参数中设置尺寸与原点位置：

```
global_costmap:
  global_costmap:
    ros__parameters:
      ...
      width: 50
      height: 50
      origin_x: 25.0
      origin_y: 25.0
```

我们提供了 rolling costmap 配置的 [Nav2 params 文件](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/config/nav2_no_map_params.yaml) 与 [launch 文件](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/gps_waypoint_follower.launch.py) 来整合全部内容。请记住，robot_localization 的 GPS 配置只是搭建全局定位系统的手段；Nav2 仍是笛卡尔导航栈，你仍可使用其全部笛卡尔工具。要确认一切正常，启动提供的 launch 文件（该文件也会启动 gazebo 与 RL，若你已在前面步骤中运行，请先关闭），并使用 rviz 向机器人发送目标：

```
ros2 launch nav2_gps_waypoint_follower_demo gps_waypoint_follower.launch.py use_rviz:=True
```

下方 gif 展示 Nav2 自主导航机器人的效果：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/assets/navigation_check.gif" alt="navigation_check.gif" width="800">

</p>

### 3 - 交互式 GPS Waypoint Follower

完整系统配置完成后，让我们利用 Nav2 GPS waypoint follower 能力，导航到直接以 GPS 坐标表达的目标。本 demo 希望构建类似 rviz 的交互界面，允许在地图上点击，使机器人导航到点击位置。我们将使用 mapviz 在 `wgs84` 参考 frame 上的 point click publisher，它会在卫星图像上发布被点击点的 GPS 坐标，消息类型为 `PointStamped`。这是启动自定义 GPS 导航配置的很好方式！

为此提供了 [interactive_waypoint_follower](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/nav2_gps_waypoint_follower_demo/interactive_waypoint_follower.py) Python 节点。它订阅 mapviz 的 topic，并使用 `nav2_simple_commander` 中的 `BasicNavigator` 调用 `/follow_gps_waypoints` action server，将点击点作为目标。在 source 工作空间且其余系统仍在运行时，执行：

```
ros2 run nav2_gps_waypoint_follower_demo interactive_waypoint_follower
```

现在你可以在 mapviz 地图上点击希望机器人前往的位姿。下方 gif 展示机器人穿越一些障碍物导航至终点线：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/assets/interactive_wpf.gif" alt="interactive_wpf.gif" width="800">

</p>

### 4 - 记录式 GPS Waypoint Follower 与航点记录

最后，让机器人依次通过一组预定义 GPS 航点。我们提供了 [waypoint logging tool](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/nav2_gps_waypoint_follower_demo/gps_waypoint_logger.py)，它订阅机器人 GPS 与 IMU，并提供简单 GUI，按需将机器人坐标与 heading 保存到 `yaml` 文件，格式如下：

```
waypoints:
- latitude: 38.161491054181276
  longitude: -122.45464431092836
  yaw: 0.0
- latitude: 38.161587576524845
  longitude: -122.4547994038464
  yaw: 1.57
```

让我们记录一些供机器人跟随的航点。source 工作空间，在其余系统运行时执行：

```
ros2 run nav2_gps_waypoint_follower_demo gps_waypoint_logger </path/to/yaml/file.yaml>
```

若未提供保存路径，默认会保存到 `home` 目录，文件名为 `gps_waypoints.yaml`。节点启动后，你会看到带按钮的小 GUI，用于记录航点。现在可以移动机器人并点击按钮记录其位置，如下 gif 所示：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/assets/waypoint_logging.gif" alt="waypoint_logging.gif" width="800">

</p>

之后你应在指定位置得到上述格式的 `yaml` 文件。现在让机器人跟随记录的航点。为此提供了 [logged_waypoint_follower](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/nav2_gps_waypoint_follower_demo/logged_waypoint_follower.py) 节点，它接收航点文件路径作为参数，并使用 `nav2_simple_commander` 中的 `BasicNavigator` 将记录的目标发送到 `/follow_gps_waypoints` action server。若未提供路径，节点使用 `nav2_gps_waypoint_follower_demo` 软件包中的 [默认航点](https://github.com/ros-navigation/navigation2_tutorials/tree/master/nav2_gps_waypoint_follower_demo/config/demo_waypoints.yaml)。

在 source 工作空间且其余系统运行时，执行：

```
ros2 run nav2_gps_waypoint_follower_demo logged_waypoint_follower </path/to/yaml/file.yaml>
```

你应能看到机器人跟随先前记录的航点：

<p align="center">

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/assets/logged_waypoint_follower.gif" alt="logged_waypoint_follower.gif" width="800">

</p>

## 结论

本教程讨论了使用 GPS 传感器配合 RL 与 `navsat_transform` 节点进行全局定位，并介绍了带 GPS 装备机器人的 Gazebo 仿真配置。还讲解了 Nav2 在 GPS 定位下导航所需的配置变更，并强调了 global costmap 的几种不同配置方式。最后展示了 Nav2 GPS waypoint follower 的能力，作为在户外环境中使用该栈的示例。

本教程应可作为在户外机器人上使用 Nav2 搭建自主导航的良好起点，但用户应记住，GPS 只是为栈提供全局定位的手段，Nav2 的全部笛卡尔工具仍然可用，可在此基础上超越 GPS waypoint follower，根据各用例构建自定义自主应用。

祝户外导航愉快！
