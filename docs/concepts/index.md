# Navigation Concepts（导航概念）

> 原文：[Navigation Concepts](https://docs.nav2.org/concepts/index.html)

本页旨在帮助新的机器人开发者熟悉移动机器人导航相关概念，尤其是理解并参与本项目所需的概念。

## ROS 2

ROS 2 是 Nav2 使用的核心中间件。若你对此还不熟悉，请先阅读 [ROS 2 文档](https://docs.ros.org/en/rolling/)再继续。

### Action Server

与 ROS 中一样，Action Server 是控制长时间运行任务（如导航）的常用方式。本栈对 Action 的使用更为广泛，某些情况下也没有简单的 Topic 接口可供替代。作为 ROS 2 开发者，理解 Action Server 尤为重要。一些简单的 CLI 示例可在 [ROS 2 文档](https://docs.ros.org/en/rolling/Tutorials/Understanding-ROS2-Actions.html)中找到。

Action Server 与典型的 Service Server 类似。客户端会请求完成某项任务，但该任务可能耗时较长。例如，让推土机铲斗抬起，或让机器人向右移动 10 米。

在这种情况下，Action Server 与客户端允许我们在另一进程或线程中调用长时间运行的任务，并返回一个代表结果的 future。此时可以阻塞等待 Action 完成，但你也可以偶尔检查 Action 是否完成，并在客户端线程中继续处理其他工作。由于是长时间运行的任务，Action Server 还会向客户端提供反馈（feedback）。反馈内容可以是任意类型，并在 ROS 的 `.action` 文件中与请求和结果类型一同定义。在推土机示例中，请求可能是某个角度，反馈可能是剩余待移动的角度，结果则是带最终角度的成功或失败布尔值。在导航示例中，请求可能是目标位姿，反馈可能是已导航时间和到目标的距离，结果则是表示成功与否的布尔值。

可通过向 Action Client 注册回调来同步收集反馈和结果，也可通过异步请求共享 future 对象中的信息来收集。两种方式都需要 spin 客户端节点以处理回调组。

本栈使用 Action Server 通过 `NavigateToPose` Action 消息与最高层的 Behavior Tree（BT）Navigator 通信。BT Navigator 也使用 Action Server 与后续更小的 Action Server 通信，以计算路径、控制输出和恢复行为。每个 Action Server 在 `nav2_msgs` 中都有各自唯一的 `.action` 类型，用于与服务器交互。

### Lifecycle Nodes and Bond

Lifecycle（或更准确地说，Managed）节点是 ROS 2 特有的概念。更多信息见[此处](https://design.ros2.org/articles/node_lifecycle.html)。这类节点包含用于 ROS 2 服务器启动与关闭的状态机转换，有助于在系统启动和关闭时获得确定性行为，也便于用户以合理的方式组织程序，以满足商业用途和调试需求。

节点启动时处于 unconfigured 状态，仅执行节点的构造函数，其中不应包含任何 ROS 网络设置或参数读取。随后由 launch 系统或提供的 Lifecycle Manager 将节点 configure 并 transition 到 inactive 状态。之后，可通过 activating 阶段将节点 activate。

activate 状态下，节点可以处理信息并完全就绪运行。configure 阶段会触发 `on_configure()` 方法，设置所有参数、ROS 网络接口，以及（对安全系统而言）所有动态分配的内存。activate 阶段会触发 `on_activate()` 方法，激活 ROS 网络接口并设置程序中的状态以开始处理信息。

关闭时，我们依次 transition 到 deactivating、cleaning up、shutting down，最终进入 finalized 状态。在这些阶段中，网络接口会依次 deactivate 并停止处理、释放内存、干净退出。

Lifecycle 节点框架在本项目中广泛使用，所有服务器都采用它。若条件允许，所有 ROS 系统最好都使用 Lifecycle 节点，这是最佳实践。

在 Nav2 中，我们使用 LifecycleNode 的封装类 `nav2_util::LifecycleNode`。该封装简化了 LifecycleNode 在典型应用中的许多复杂细节，还包含一个 `bond` 连接，供 Lifecycle Manager 确保服务器 transition 启动后仍保持 active。若某个服务器崩溃，它会通知 Lifecycle Manager 并 transition 整个系统下线，以避免严重故障。详见 [Eloquent to Foxy](https://docs.nav2.org/migration/Eloquent.html#eloquent-migration)。

## Behavior Trees

Behavior Tree（BT）在复杂机器人任务中越来越常见。它是一种由待完成任务构成的树形结构，为定义多步骤或多状态应用提供了更可扩展、更易理解的框架。这与可能拥有数十个状态和数百条转换的有限状态机（FSM）形成对比。以踢足球的机器人为例：将比赛逻辑嵌入 FSM 会既困难又容易出错，因为状态和规则众多；此外，像“从左侧、右侧还是中路射门”这类建模选择也尤其不清晰。而使用 BT，可以创建并复用“踢球”“行走”“走向球”等基本原语来组合多种行为。更多信息见[此书](https://arxiv.org/abs/1709.00084)。强烈建议阅读第 1–3 章以理解术语和工作流程，大约只需 30 分钟。

Behavior Tree 为导航逻辑提供了正式结构，既可用于构建复杂系统，也可借助高级工具进行可验证、可证明正确的形式化分析。将应用逻辑集中在 Behavior Tree 中，并通过独立的任务服务器（仅通过树传递数据）通信，便于进行形式化分析。

本项目使用 [BehaviorTree.CPP V4](https://www.behaviortree.dev/) 作为 Behavior Tree 库。我们在 `BT Navigator` 中创建可组装成树的节点插件。节点插件加载到 BT 中，解析树的 XML 文件时，已注册的名称会与之关联。随后即可遍历 Behavior Tree 执行导航。

选用该库的原因之一是它支持加载子树（subtree）。这意味着 Nav2 的 Behavior Tree 可以加载到更高层的 BT 中，将本项目作为节点插件使用。例如在足球场景中，可将 Nav2 的 Behavior Tree 作为“走向球”节点，与球检测一起构成更大任务的一部分。此外，我们还提供 `NavigateToPoseAction` 插件（以及其他插件）供 BT 使用，从而可通过常规 Action 接口从客户端应用调用 Nav2 栈。

其他系统也可用于设计复杂的自主行为，例如层次化有限状态机（HFSM）。选择 Behavior Tree 是因为它在机器人及相关行业中广泛流行，且很大程度上来自用户需求。不过，由于 Nav2 采用独立的任务服务器架构，若未来有需求和贡献，提供 `nav2_hfsm_navigator` 包并不困难。

## Navigation Servers

Planner 和 Controller 是导航任务的核心。Recovery 用于让机器人脱离困境或处理各类问题，使系统具备容错能力。Smoother 可用于进一步提升规划路径的质量。本节分析围绕它们的一般概念及其在本项目中的用途。

### Planner, Controller, Smoother, Route, and Behavior Servers

本项目中的五个 Action Server 是 planner、behavior、smoother、route 和 controller server。

这些 Action Server 用于托管算法插件映射，以完成各种任务，并托管算法插件计算输出所需的环境表示。

planner、smoother 和 controller server 会在运行时配置要使用的算法名称（别名）和类型。类型是已注册的 pluginlib 名称，名称则是任务的别名。例如，使用别名为 `FollowPath` 的 DWB controller，因为它跟随参考路径。此时，DWB 的所有参数都应放在该命名空间下，例如 `FollowPath.<param>`。

这三个 server 随后暴露与其任务对应的 Action 接口。当 Behavior Tree tick 相应的 BT 节点时，会调用 Action Server 处理任务。server 内部的 Action 回调会按名称（如 `FollowPath`）调用所选算法，该名称映射到特定算法。这样用户可以在 Behavior Tree 中将所用算法抽象为算法类别。例如，可以有 `N` 个 controller 插件分别用于跟随路径、对接充电器、避开动态障碍物或与工具交互。将这些插件放在同一 server 中，用户可以使用单一的环境表示对象，而复制该对象成本很高。

对于 behavior server，每个 behavior 也有各自的名称，但每个插件还会暴露各自的 Action Server。这是因为可能创建的 behavior action 种类很多，无法共享单一简单接口。behavior server 还包含对 local costmap 的 costmap 订阅器，接收来自 controller server 的实时更新以计算任务。这样做是为了避免复制多个 local costmap 实例，因为复制在计算上代价很高。

route server 不像 planner 或 controller server 那样包含多种“路由算法”。它使用导航图计算路由，并通过一组插件对图中的边评分、解析图文件，并在必要时沿路由执行操作。与 freespace 规划不同，它使用可生成的图来计算路由，该图可表示车道、机器人允许通行的区域、示教复现路线、城市道路等。

此外，由于 BT 节点只是调用 Action 的简单插件，也可以创建新的 BT 节点来调用其他 Action 类型的 Action Server。建议尽可能始终使用提供的 server。若因插件或 Action 接口需要新 server，框架也支持扩展。新 server 应使用新的类型和插件接口，与现有 server 类似。还需要创建新的 BT 节点插件来调用新 Action Server——但通过大量使用 server 和插件，无需 fork 或修改 Nav2 仓库本身。

若你发现需要新的 pluginlib 定义或 Action 类型接口，请提交 issue，看看能否在同一接口中解决。

### Planners

Planner 的任务是计算路径以满足某个目标函数。根据术语和所选算法，路径也可称为 route。两个典型示例是：计算到目标的 plan（例如从当前位置到目标），或 complete coverage（例如规划覆盖所有自由空间）。planner 可访问全局环境表示及缓冲到其中的传感器数据。Planner 可用于：

- 计算最短路径
- 计算 complete coverage 路径
- 沿稀疏或预定义 route 计算路径

Nav2 中 planner 的一般任务是从当前位姿到目标位姿计算有效且可能最优的路径。不过，也支持多种 plan 和 route 类别。

### Controllers

Controller（在 ROS 1 中也称为 local planner）用于跟随全局计算的路径或完成局部任务。controller 可访问局部环境表示，以尝试计算机器人底盘可行的控制输出。许多 controller 会在空间中前向投影机器人，并在每次更新迭代中计算局部可行路径。Controller 可用于：

- 跟随路径
- 使用里程计坐标系中的检测器对接充电站
- 进入电梯
- 与工具交互

Nav2 中 controller 的一般任务是计算有效的控制输出以跟随全局 plan。不过，存在多种 controller 和 local planner 类别。本项目的目标是使所有 controller 算法都能作为该 server 的插件，用于常见的研究和工业任务。

### Behaviors

Recovery behavior 是容错系统的重要组成部分。recovery 的目标是处理未知或故障条件，并自主应对。例如，感知系统故障导致环境表示充满虚假障碍物时，可触发 clear costmap recovery 以允许机器人移动。

另一个例子是机器人因动态障碍物或控制不佳而卡住。若允许，后退或原地旋转可让机器人从不利位置进入可成功导航的自由空间。

最后，在完全失败的情况下，recovery 可通知操作员寻求帮助，例如通过 email、SMS、Slack、Matrix 等。

值得注意的是，behavior server 不仅可以承载 recovery behavior，还可以承载任何 behavior，以共享 costmap 或 TF buffer 等昂贵资源。每个 behavior 都可以有自己的 API。

### Smoothers

Planner 搜索路径的最优性准则通常低于真实需求，因此额外的路径 refinement 往往很有价值。Smoother 正是为此引入，通常负责减少路径锯齿和平滑突兀旋转，也可利用全局环境表示增大与障碍物及高代价区域的距离。

与 planner 内置 smoother 相比，使用独立 smoother 的优势在于：可以组合不同的 planner 与不同的 smoother，或在需要时对 smoothing 进行精细控制，例如仅 smooth 路径的某一段。

Nav2 中 smoother 的一般任务是接收路径并返回改进后的版本。不过，对于不同输入路径，改进准则和获取方式各异，因此可以注册多种 smoother。

### Route

Route server 是一种 specialized planner，使用导航图而非 freespace costmap 计算 route。route 是在预定义导航图的节点和有向边集合中，从起点到终点的最优通行方式。该导航图可表示车道、机器人允许通行的区域、示教复现路线、城市道路等。

### Robot Footprints

值得一提的是，在 costmap 中，我们将机器人 footprint 设置为半径为 `robot_radius` 的圆，或表示任意多边形的点集 `footprint`（若机器人为非圆形）。也可通过 costmap 的 `~/footprint` topic 随时间调整，以便根据机器人状态变化（例如附加机械臂运动、搬运托盘或其他改变机器人形状的动作）更新多边形。Planner 和 controller 会自动使用该多边形。

### Waypoint Following

Waypoint following 是导航系统的基本功能，它告诉系统如何使用导航到达多个目的地。

`nav2_waypoint_follower` 包含一个 waypoint following 程序，并为特定任务执行器提供插件接口。若你需要到达某位置并完成特定任务（如拍照、拾取箱子或等待用户输入），这会很有用。它也是如何在示例应用中使用 Nav2 的良好演示。

不过，它不仅仅是一个示例应用。对于 fleet manager / dispatcher，有两种思路：

- 笨机器人；聪明的集中式 dispatcher
- 聪明机器人；笨的集中式 dispatcher

在第一种思路中，`nav2_waypoint_follower` 足以创建生产级的 onboard 解决方案。由于 autonomy 系统 / dispatcher 在分配任务时会考虑机器人位姿、电量、当前任务等，机器人上的应用只需关注手头的任务，而不必处理系统中的其他复杂因素。此时，可将向 waypoint follower 的请求视为 1 单位工作（例如仓库中 1 次拣选、1 圈安保巡逻、1 条 aisle 等），完成任务后返回 dispatcher 获取下一任务或充电请求。在这种思路中，waypoint following 应用位于 navigation 之上、系统 autonomy 应用之下。

在第二种思路中，`nav2_waypoint_follower` 是一个不错的示例应用 / 概念验证，但要在机器人上构建更稳健的 solution，waypoint following / autonomy 系统需要承担更多职责。此时应使用 `nav2_behavior_tree` 包创建自定义的应用级 Behavior Tree，通过 navigation 完成任务。这可以包括检查电量并在任务中途返回 dock 的子树，或处理多于 1 单位工作的更复杂任务。未来将提供 `nav2_bt_waypoint_follower`（名称可能调整），以便更轻松地创建此类应用。在这种思路中，waypoint following 应用与系统 autonomy 联系更紧密，在许多情况下就是系统 autonomy 本身。

两种思路没有优劣之分，主要取决于机器人完成的任务、所处环境类型以及可用的 cloud 资源。对许多业务场景而言，这种区分往往非常明确。

当全局定位由 [robot_localization](https://github.com/cra-ros-pkg/robot_localization/) 的 `navsat_transform` 节点（也可由 Fuse 或其他来源）提供时，`nav2_waypoint_follower` 也支持 GPS waypoint following。`nav2_waypoint_follower` 中有名为 `/follow_gps_waypoints` 的 Action Server，可直接接收 GPS 坐标表达的目标，将其转换为全局坐标系中的笛卡尔目标，并作为笛卡尔 waypoint 执行。

## State Estimation

在导航项目中，按照社区标准，需要提供两个主要变换：`map` 到 `odom` 的变换由定位系统（localization、mapping、SLAM）提供，`odom` 到 `base_link` 的变换由里程计系统提供。

> **注意**
>
> 使用导航系统并不要求机器人必须配备 LIDAR，也不要求必须使用基于 LIDAR 的碰撞避免、定位或 SLAM。不过，我们提供了使用 LIDAR 实现这些功能的说明，并支持经过验证的实现。你同样可以使用基于视觉或深度的定位系统，并使用其他传感器进行碰撞避免。唯一要求是，你的实现方式需遵循以下标准。

### Standards

[REP-105](https://www.ros.org/reps/rep-0105.html) 定义了导航及更广泛的 ROS 生态所需的坐标系和约定。应始终遵循这些约定，以便利用社区中丰富的定位、里程计和 SLAM 项目。

简而言之，REP-105 要求至少构建包含完整 `map` -> `odom` -> `base_link` -> `[sensor frames]` 的 TF 树。TF2 是 ROS 2 中我们用于表示和获取时间同步变换的时变变换库。全局定位系统（GPS、SLAM、Motion Capture）的职责是至少提供 `map` -> `odom` 变换。随后由里程计系统提供 `odom` -> `base_link` 变换。相对 `base_link` 的其余变换应为静态，并在 [URDF](http://wiki.ros.org/urdf) 中定义。

### Global Positioning: Localization and SLAM

全局定位系统（GPS、SLAM、Motion Capture）的职责是至少提供 `map` -> `odom` 变换。我们提供 `amcl`，这是一种基于粒子滤波、在静态 map 中进行定位的 Adaptive Monte-Carlo Localization 方法。我们还提供 SLAM Toolbox 作为默认 SLAM 算法，用于定位并生成静态 map。

这些方法还可能产生其他输出，包括 position topic、map 或其他元数据，但必须提供该变换才有效。多种定位方法可使用 robot localization 融合，下文将进一步讨论。

### Odometry

里程计系统的职责是提供 `odom` -> `base_link` 变换。里程计可来自多种来源，包括 LIDAR、RADAR、wheel encoder、VIO 和 IMU。里程计的目标是基于机器人运动提供平滑、连续的局部坐标系。全局定位系统会更新相对全局坐标系的变换，以补偿里程计漂移。

通常使用 [Robot Localization](https://github.com/cra-ros-pkg/robot_localization/) 进行此类融合。它会接收 `N` 个不同类型的传感器，并向 TF 和 topic 提供连续平滑的里程计。典型的移动机器人 setup 可能融合来自 wheel encoder、IMU 和视觉的里程计。

随后可将平滑输出用于 dead-reckoning 以实现精确运动，并在全局位置更新之间准确更新机器人位姿。

## Environmental Representation

环境表示是机器人感知其环境的方式。它也是各种算法和数据源将其信息合并到同一空间的中心位置。Planner、controller 和 recovery 使用该空间安全高效地计算任务。

### Costmaps and Layers

当前的环境表示是 costmap。Costmap 是由 cell 组成的规则 2D 网格，每个 cell 包含 unknown、free、occupied 或 inflated cost。随后搜索该 costmap 以计算全局 plan，或采样以计算局部控制输出。

各种 costmap layer 作为 pluginlib 插件实现，将信息缓冲到 costmap 中，包括来自 LIDAR、RADAR、sonar、depth image 等的信息。在输入 costmap layer 之前处理传感器数据可能更明智，但这取决于开发者。

可创建 costmap layer 以使用 camera 或 depth 传感器检测并跟踪场景中的障碍物，用于碰撞避免。此外，layer 可根据某些规则或启发式算法性地改变底层 costmap。最后，它们还可将实时数据缓冲到 2D 或 3D 世界中，用于二元障碍物标记。

### Costmap Filters

设想你在标注 map 文件（或任意 image 文件），以便根据标注 map 中的位置触发特定行为。标注示例包括 keep out zone（避免在区域内规划），或为 marked 区域指定最大速度。这种标注 map 称为“filter mask”。就像覆盖在表面上的 mask 一样，它可以与主 map 大小、位姿和比例相同，也可以不同。filter mask 的主要目标是在 map 上标记具有额外特性或行为变化的区域。

Costmap filter 是基于 costmap layer 的方法，将在 filter mask 中标注的空间相关行为变化应用到 Nav2 栈中。Costmap filter 作为 costmap 插件实现。这些插件称为“filter”，因为它们根据 filter mask 上的空间标注过滤 costmap。要生成 filtered costmap 并在标注区域改变机器人行为，filter 插件会读取来自 filter mask 的数据。该数据被线性变换为 filter space 中的 feature map。有了变换后的 feature map 以及 map/costmap、任意传感器数据和当前机器人坐标，filter 即可更新底层 costmap，并根据机器人所在位置改变其行为。例如，可通过 costmap filter 实现以下功能：

- Keep-out / 安全区域，机器人永不进入
- 速度限制区域，进入后机器人最大速度受限
- 工业环境和仓库中机器人通行的 preferred lane

### Other Forms

还存在多种其他形式的环境表示，包括：

- gradient map，类似 costmap，但表示表面梯度以检查 traversibility
- 3D costmap，在 3D 中表示空间，但需要 3D planning 和 collision checking
- mesh map，类似 gradient map，但包含多个角度的 surface mesh
- “Vector space”，接收传感器信息并使用机器学习检测并跟踪单个物品和位置，而非缓冲离散点

## Nav2 Academic Overview

---

返回 [仓库首页](../../README.md)
