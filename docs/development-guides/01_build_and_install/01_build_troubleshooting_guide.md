# Build Troubleshooting Guide（构建排错指南）

> 原文：[Build Troubleshooting Guide](https://docs.nav2.org/development_guides/build_docs/build_troubleshooting_guide.html)  
> 所属：[Build and Install](index.md)

## Common Nav2 Dependencies Build Failures（常见依赖构建失败）

- 确保 `.bashrc` 中**没有**设置 ROS 相关环境变量。打开新终端后再次尝试构建。
- 确保对正确的 ROS 2 发行版运行了 rosdep：  
  `rosdep install -y -r -q --from-paths src --ignore-src --rosdistro <ros2-distro>`
- 确保已 source ROS 2 安装目录或 ROS 2 主构建工作空间中的 `setup.bash`（如适用）。检查是否能运行 talker / listener 节点。
- 确保已 source `nav2_depend_ws/install` 中的 `setup.bash`。
- 检查 ROS 版本与发行版是否正确：`printenv | grep -i ROS`
- 若启动时出现大量关于 `map` 或 `odom` 坐标系不存在的错误，请记得激活驱动（或仿真中的 Gazebo），并在 `map` 坐标系中设置初始位姿。Costmap2D 会在完整 TF 树可用之前阻塞激活。
- 若看不到变换或服务器未运行，请确认已激活生命周期节点（lifecycle nodes）。
- 在 [GitHub Issues](https://github.com/ros-navigation/navigation2/issues) 中搜索类似问题。
- 确认使用了与发行版匹配的正确分支。不存在将 `DistroA` 分支用于 `DistroB` 的跨发行版支持。主开发分支使用 Rolling 发行版。

仍无法解决？请告诉我们。[提交工单](https://github.com/ros-navigation/navigation2/issues/new)。

## Reporting Issue（报告问题）

若在构建 Navigation2 时遇到任何问题，可使用 [GitHub](https://github.com/ros-navigation/navigation2/issues) Issues 选项卡中的搜索工具，也随时欢迎 [开新工单](https://github.com/ros-navigation/navigation2/issues/new)。

---

返回 [Build and Install](index.md) · [Development Guides](../index.md)
