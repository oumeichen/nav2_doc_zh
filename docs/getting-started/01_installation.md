# 安装（Installation）

> 原文章节：[Installation](https://docs.nav2.org/getting_started/index.html#installation)  
> 所属：[Getting Started](index.md)

## 版本说明

从 **Jazzy** 开始，ROS 2 引入了新的 **Gazebo Modern** 仿真器，用以替代 Gazebo Classic。因此，在 Jazzy 及更新发行版中，安装包与安装步骤略有不同，以便拉取正确的依赖包。

## 安装 ROS 2

请按照官方文档安装 ROS 2 二进制包：

- [ROS 2 二进制包安装指南](https://docs.ros.org/en/rolling/Installation/Ubuntu-Install-Debians.html)（请选择与你使用的发行版对应的页面）

## 配置 ROS 2 环境

安装完成后，加载 ROS 2 环境：

```bash
source /opt/ros/<ros2-distro>/setup.bash
```

将 `<ros2-distro>` 替换为实际发行版名称，例如：`humble`、`jazzy`、`kilted` 等。

## 安装 Nav2 软件包

使用操作系统的包管理器安装 Nav2：

```bash
sudo apt install ros-$ROS_DISTRO-navigation2
sudo apt install ros-$ROS_DISTRO-nav2-bringup
```

其中 `$ROS_DISTRO` 会自动对应当前 ROS 2 发行版。

## 安装演示用机器人（TurtleBot）与 Gazebo 支持

### Jazzy 及更新版本（Gazebo Modern）

安装面向 Gazebo Modern 的 TurtleBot 3 & 4 相关包。通常在安装 `nav2_bringup` 时会自动一并安装：

```bash
sudo apt install ros-$ROS_DISTRO-nav2-minimal-tb*
```

### Iron 及更早版本（Gazebo Classic）

安装面向 Gazebo Classic 的 TurtleBot 3 包：

```bash
sudo apt install ros-$ROS_DISTRO-turtlebot3-gazebo
```

## 小结

| 发行版 | 仿真器 | 需额外安装的演示包 |
|--------|--------|-------------------|
| Jazzy 及更新 | Gazebo Modern | `ros-$ROS_DISTRO-nav2-minimal-tb*` |
| Iron 及更早 | Gazebo Classic | `ros-$ROS_DISTRO-turtlebot3-gazebo` |

安装完成后，请继续阅读 [运行示例](02_running_the_example.md)。

---

返回 [Getting Started](index.md) · 下一节：[运行示例](02_running_the_example.md)
