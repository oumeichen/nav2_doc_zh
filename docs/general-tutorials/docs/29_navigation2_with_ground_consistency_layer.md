# 使用 3D 激光雷达进行地面地形分割

> 原文：[Ground Terrain Segmentation using 3D Lidar](https://docs.nav2.org/tutorials/docs/navigation2_with_ground_consistency_layer.html)  
> 所属：[General Tutorials](../index.md)

## 目录

- [概述](#概述)
- [环境要求](#环境要求)
- [安装步骤](#安装步骤)
- [地面分割概述](#地面分割概述)
- [Ground Consistency Layer](#ground-consistency-layer)
- [用例](#用例)
- [实际示例：运行演示](#实际示例运行演示)
- [结论](#结论)
- [扩展主题](#扩展主题)

## 概述

在本教程中，我们演示 Nav2 的地形感知 costmap 层，它使用 3D 激光雷达地面分割。[ground consistency costmap layer](https://github.com/dfki-ric/nav2_ground_consistency_costmap_plugin) 允许用户将地形分类为可通行地面和障碍物，以在非平面环境中实现智能户外导航，创建更智能、更安全的 costmap。

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_ground_consistency_layer/assets/ground_consistency_layer.gif" alt="ground_consistency_layer.gif" width="800">

Ground Consistency Layer 实际运行：绿色点为地面，洋红色点为叠加在 costmap 上的障碍物

## 环境要求

本教程需要 ROS 2 Jazzy 和 Nav2。若尚未安装 Nav2，请先查看我们的 [Getting Started](../../getting-started/index.md) 页面再继续。

## 安装步骤

本教程使用 `vcstool` 管理仓库依赖。使用 apt 安装：

```
sudo apt-get install python3-vcstool
```

### 设置教程包和依赖

创建并准备工作空间：

```
# Create workspace
mkdir -p ~/nav2_ws/src
cd ~/nav2_ws/src

# Clone navigation2_tutorials repository
git clone -b jazzy https://github.com/ros-navigation/navigation2_tutorials.git
```

现在，安装所有依赖（包括地面分割、KISS-ICP 里程计和 ground consistency costmap 插件）：

```
cd ~/nav2_ws

# Import all demo dependencies from the .repos file
vcs import src < src/navigation2_tutorials/nav2_lidar_ground_segmentation_demo/dependencies.repos

# Install ROS package dependencies
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src --rosdistro jazzy -y
```

### 构建演示

构建教程包及其所有依赖：

```
cd ~/nav2_ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install --packages-up-to nav2_lidar_ground_segmentation_demo --cmake-args -DCMAKE_BUILD_TYPE=RELEASE
source install/setup.bash
```

## 地面分割概述

点云数据中的地面分割是在非平凡、非平面地形上操作时将地面点与障碍物点分离的过程。此任务对移动机器人感知至关重要，安全性和可靠操作取决于对障碍物和可导航表面的精确检测。单次 LiDAR 扫描可包含超过一百万个点，在感兴趣区域内捕获地面和障碍物表面。然而，并非所有点对下游感知任务同等相关。准确的地面分割对于自主系统中可靠的感知、可通行性分析、导航和地图生成至关重要。通过有效区分地面点和障碍物点，我们可以创建更准确的 costmap，使机器人能够在复杂环境中安全高效地导航。

地面分割的优势：

- **增强的可通行性分析**：准确识别可通行地形以进行安全导航规划
- **更好的障碍物检测**：将处理集中在实际障碍物而非地形变化上
- **稳健的坡度处理**：区分可导航坡度和实际阻塞障碍物
- **提高计算效率**：在处理前过滤无关点，减少内存和 CPU 使用
- **地下/隧道导航**：在传统 costmap 失效的挑战性环境中实现导航

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_ground_consistency_layer/assets/raw_points.png" alt="raw_points.png" width="800">

原始输入点云

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_ground_consistency_layer/assets/segmented_points.png" alt="segmented_points.png" width="800">

基于 [GSeg3D](https://github.com/dfki-ric/ground_segmentation_ros2) 分割的地面（绿色）和障碍物点（洋红色）

虽然地面分割传统上用于从 costmap 中过滤地面点，但我们可以相反地在决策过程中使用地面点来实现证据累积和基于高度的分类系统。这种方法在户外挑战性环境中创建更准确、更稳定的 costmap。

## Ground Consistency Layer

Ground Consistency 是一个 costmap 层，利用地面分割为挑战性户外环境中的导航创建更可靠的占用估计。虽然它可以与任何地面分割算法配合使用，但我们建议使用 GSeg3D，该插件最初就是为此开发的。

主要特性：

- **基于证据的概率方法**：在多次传感器观测中维持地面和障碍物点的累积证据，而非对单个测量做二元决策
- **证据竞争**：地面和障碍物点竞争以确定每个 costmap 单元的真实占用状态，减少假阳性和假阴性
- **基于高度的分类**：通过评估障碍物相对于局部地面水平的高度，区分实际障碍物和地形变化（如坡度、小凸起）
- **时间稳定性**：证据随时间累积和衰减，在占用/自由状态之间创建平滑过渡，同时保持对环境变化的响应性
- **噪声弹性**：通过要求持续证据才将单元标记为 occupied 来防止孤立传感器噪声

### 配置和调谐

我们现在将配置 Nav2 在其 local costmap 中使用 ground consistency 层。建议在 local costmap 中使用该层，因为它依赖实时传感器数据，设计用于短期占用估计。为安全起见，与 inflation layer 一起使用以在检测到的障碍物周围创建缓冲。

以下是 local costmap 的示例配置：

```
local_costmap:
  local_costmap:
    ros__parameters:
      # ... other costmap settings ...
      plugins: ["ground_consistency", "inflation_layer"]

      ground_consistency:
        plugin: "nav2_ground_consistency_costmap_plugin::GroundConsistencyLayer"
        ground_points_topic: /ground_segmentation/ground_points
        nonground_points_topic: /ground_segmentation/obstacle_points
        tf_timeout: 0.1
        min_clearance: 0.1
        robot_height: 0.92
        maximum_height_filter: 2.0
        ground_inc: 1.0
        nonground_inc: 1.5
        nonground_decay: 0.93
        ground_decay: 0.80
        max_score: 5000.0
        nonground_occ_thresh: 6.0
        nonground_prob_thresh: 0.75
        enable_kpi_logging: false
        discretize_costs: true
        max_data_range: 50.0
        ground_neighbor_search_cells: 0

      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.7
```

该层的行为取决于您的具体用例（地形类型、机器人大小、传感器特性）。以下是关键参数及调谐方法：

**Robot Height (`robot_height`)**

- 设置为机器人的实际高度
- 该层使用此值根据相对于地面的高度将障碍物分类为阻塞或非阻塞
- 示例：Husky 机器人 = 0.92m

**Evidence Accumulation (`ground_inc`, `nonground_inc`)**

- 更高的增量 = 对观测的更快响应
- 保持 `nonground_inc > ground_inc`，因为我们希望 nonground 证据比 ground 证据累积更快。这创建了偏向安全的 bias
- 典型比例：ground 1.0，nonground 1.5

**Evidence Decay (`ground_decay`, `nonground_decay`)**

- Ground decay（较低值）：我们更快地衰减 ground 证据，以便 costmap 快速适应地形变化（例如，移动到斜坡上）。使用 0.80-0.85 以实现响应式地形适应
- Nonground decay（较高值）：我们希望障碍物持续更长时间，以防止传感器噪声导致的闪烁。使用 0.90-0.95 以实现稳定的障碍物标记
- 差异创建时间滞后：障碍物比 ground 证据被相信的时间更长

**Height Filtering (`min_clearance`, `maximum_height_filter`)**

- `min_clearance`：机器人能检测的最小凸起。太低 = 对噪声敏感；太高 = 遗漏小障碍物
- `maximum_height_filter`：头顶 canopy/天花板高度。高于此的对象被忽略
- 有时，地面分割可能将地面点分类为障碍物（例如，由于传感器噪声或非常不平的地形）。设置合理的 `min_clearance` 可以防止这些误分类阻塞导航

**Neighbor Search (`ground_neighbor_search_cells`)**

- 0 = 仅使用当前单元中的 ground 点进行高度估计
- 1-3 = 平均相邻单元的 ground 高度（更稳定但响应较慢）
- 在非常不平的地形上使用，单元可能缺少 ground 点，或当低分辨率激光雷达数据导致 ground 点稀疏时

**Decision Thresholds (`nonground_occ_thresh`, `nonground_prob_thresh`)**

这两个阈值在两阶段过滤器中协同工作：

- `nonground_occ_thresh`：所需的最低分数（累积证据）。默认 `nonground_inc: 1.5` 时，值 6.0 表示需要约 4 次障碍物点观测才考虑将单元标记为 LETHAL。这是防止孤立传感器噪声的主要防御
- `nonground_prob_thresh`：所需概率置信度（分数通过后）。即使有足够的累积证据，观测也必须高度一致（默认 75%）才实际标记为 LETHAL

为什么两者都需要？单独使用 `nonground_prob_thresh` 会在单个高置信度假阳性点上触发。两者结合，需要持续的证据（多次观测）和高一致性（高置信度）。这种组合防止孤立的假阳性阻塞导航

- 对于激进导航（狭窄空间）：将 `nonground_occ_thresh` 降至 4-5，将 `nonground_prob_thresh` 增至 0.85（每个点需要更强的证据）
- 对于保守导航（安全关键）：将 `nonground_occ_thresh` 增至 8-10，将 `nonground_prob_thresh` 降至 0.5（对证据累积更宽松）

### 外部参数

Ground Segmentation Parameters - 您可能还需要为机器人调谐地面分割算法参数（例如，坡度阈值、传感器到地面的距离），以确保 ground 和 obstacle 点的正确分类，因为这直接影响该层的性能。请参阅 [GSeg3D parameters](https://github.com/dfki-ric/ground_segmentation_ros2#parameters-key) 文档。

有关所有可用参数的完整详尽参考，请参阅 [plugin documentation](https://github.com/dfki-ric/nav2_ground_consistency_costmap_plugin)。

## 用例

| 用例 | 挑战 | 解决方案 |
| --- | --- | --- |
| 不平地形与坡度 | 标准 costmap 将坡度和高程变化标记为障碍物，阻塞可通行地形上的导航 | Ground Consistency 使用地形相对高度，区分可导航坡度和实际阻塞障碍物。较低的 decay 值允许快速响应地形变化 |
| 结构物下导航 | 头顶结构（桥梁、树冠）被错误标记为阻塞 | 设置 `maximum_height_filter` 以过滤头顶障碍物。还要确保 `robot_height` 配置准确，因为它用于确定当头顶障碍物高度变化时哪些障碍物实际阻塞机器人 |
| 杂乱环境 | 树枝、树叶和小碎屑创建假阳性障碍物 | 使用 `min_clearance` 过滤机器人高度以下的碎屑；仅标记实际阻塞高度的障碍物 |
| 动态环境 | 传感器噪声导致 costmap 闪烁，频繁占用/自由状态变化 | 证据累积和衰减随时间平滑 costmap，创建时间稳定性 |

让我们看一些 ground consistency layer 实际运行的真实示例：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_ground_consistency_layer/assets/arter.gif" alt="arter.gif" width="800">

在德国不来梅 [Robotics Innovation Center](https://robotik.dfki-bremen.de/en/startpage) (DFKI) 使用 [Arter Excavator](https://robotik.dfki-bremen.de/en/research/robot-systems/arter) 的 ground consistency layer 演示

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_ground_consistency_layer/assets/botanic_garden.gif" alt="botanic_garden.gif" width="800">

在 [BotanicGarden](https://github.com/robot-pesg/BotanicGarden) 数据集中的演示

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_ground_consistency_layer/assets/citrus_farm.gif" alt="citrus_farm.gif" width="800">

在 [CitrusFarm](https://github.com/UCR-Robotics/Citrus-Farm-Dataset) 数据集中的演示

## 实际示例：运行演示

现在一切已安装并构建，让我们运行演示 Ground Consistency 层的实际示例。

### 启动仿真

在本教程中，我们将使用 Gazebo 中的 Baylands 户外世界和 Husky 机器人。

启动完整仿真：

```
ros2 launch nav2_lidar_ground_segmentation_demo lidar_ground_segmentation_demo.launch.py 2>&1 | grep -v "SampleConsensus"
```

注意：`grep -v "SampleConsensus"` 用于过滤地面分割算法中不影响演示的预期警告。若希望看到所有输出，可以省略它。

您应看到 Gazebo 在 Baylands 世界中启动 Husky：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_ground_consistency_layer/assets/husky_in_baylands.png" alt="husky_in_baylands.png" width="800">

### 观察 Ground Consistency Layer 运行

RViz2 窗口也会打开，显示 costmap 图层。

**可视化 Ground Segmentation 点（可选）**

将以下 PointCloud2 topic 添加到 RViz2 显示以可视化 ground 和 obstacle 分类：

- `/ground_segmentation/ground_points`
- `/ground_segmentation/obstacle_points`

重要：将 RViz2 目标帧速率设置为约 8 Hz，以匹配 Gazebo 中 LiDAR 传感器的发布速率。若设置更高，点云将间歇性显示。

您现在应看到分割算法的 ground 点和 obstacle 点叠加在应用了 ground consistency 层的 costmap 上：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_ground_consistency_layer/assets/rviz_window.png" alt="rviz_window.png" width="800">

**测试导航**

使用 RViz2 中的 `Nav2 Goal` 工具为机器人设置导航目标。尝试在地图的不同区域设置目标，例如斜坡上、树冠下和不平地形中。观察 ground consistency 层如何通过正确分类障碍物和可通行地面，使机器人能够在这些挑战性地形中导航：

<img src="https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_ground_consistency_layer/assets/robot_in_action.png" alt="robot_in_action.png" width="800">

## 结论

Ground Consistency costmap 层通过以下方式实现地形感知导航：

- **理解地形几何** - 区分可通行坡度和阻塞障碍物
- **高度感知过滤** - 仅标记实际阻塞机器人的障碍物
- **时间平滑** - 使用证据累积创建稳定、响应式的 costmap
- **灵活集成** - 与任何地面分割算法配合使用

您可以通过以下方式将层集成到任何基于 Nav2 的机器人：

- 安装插件
- 提供 ground/obstacle 点云（来自您选择的传感器/算法）
- 为机器人尺寸和地形配置参数
- 将其添加到 costmap 配置

该层的行为高度可调，因此从提供的默认值开始，然后根据您的具体地形和机器人特性进行调整。

## 扩展主题

### 故障排除

**Layer 未在 costmap 中使用**

- 验证插件已安装：`ros2 pkg list | grep ground_consistency`
- 检查配置中的层名称是否匹配（`ground_consistency`）
- 确保插件名称完全限定：`nav2_ground_consistency_costmap_plugin::GroundConsistencyLayer`

**没有单元被标记为障碍物**

- 验证 ground 和 obstacle 点 topic 正在发布
- 检查点云数据是否到达：`ros2 topic hz /ground_segmentation/obstacle_points`
- 若没有点到达，分割算法可能未运行或发布到错误的 topic
- 验证 `nonground_occ_thresh` 不是太高

**Costmap 过于保守（标记太多障碍物）**

- 降低 `nonground_inc`（证据累积更慢）
- 增加 `ground_decay`（ground 证据更快消失）
- 增加 `nonground_occ_thresh`（需要更高证据才标记为 occupied）
- 验证 `robot_height` 正确

**Costmap 过于激进（遗漏障碍物）**

- 增加 `nonground_inc`（证据累积更快）
- 降低 `nonground_decay`（障碍物持续更长时间）
- 降低 `nonground_occ_thresh`（较低证据即可标记为 occupied）
- 验证分割算法的点云数据质量

**头顶结构阻塞导航**

- 将 `maximum_height_filter` 增加到结构的高度
- 验证头顶点是否实际出现在点云中
- 检查 `robot_height` 是否正确设置

**性能问题**

- 若仅使用附近点，减少 `max_data_range`
- 在生产中禁用 `enable_kpi_logging`
- 验证 `ground_neighbor_search_cells` 设置适当（0 最快）

## 资助

本工作部分由 VaMEx3-APO（德国联邦研究、技术和空间部 (BMFTR) / 德国航空航天中心 (DLR)，资助 50RK2252C）和 ROBDEKON2（德国联邦研究、技术和空间部 (BMFTR)，资助 13N16537）资助。所展示代码库的开发由德国人工智能研究中心 (DFKI) 机器人创新中心在这两个项目的支持下完成。
