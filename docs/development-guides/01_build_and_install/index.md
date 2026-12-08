# Build and Install（构建与安装）

> 原文：[Build and Install](https://docs.nav2.org/development_guides/build_docs/index.html)  
> 所属：[Development Guides](../index.md)

## Install（安装）

Nav2 及其依赖以二进制包形式发布。可通过以下方式安装最新稳定版本：

### For Iron and Older

```bash
source /opt/ros/<distro>/setup.bash
sudo apt install \
  ros-$ROS_DISTRO-navigation2 \
  ros-$ROS_DISTRO-nav2-bringup \
  ros-$ROS_DISTRO-turtlebot3*
```

### For Jazzy and Newer

```bash
source /opt/ros/<distro>/setup.bash
sudo apt install \
  ros-$ROS_DISTRO-navigation2 \
  ros-$ROS_DISTRO-nav2-bringup \
  ros-$ROS_DISTRO-nav2-minimal-tb*
```

## Build（构建）

构建 Nav2 主要有以下几种方式：

- **Released Distribution Binaries** — 使用已发布的二进制依赖构建 Nav2
- **Rolling Development Source** — 使用自定义或最新源码依赖构建 Nav2
- **Docker Container Images** — 使用缓存镜像与模板化 Dockerfile 构建 Nav2

> **提示**  
> 若希望获得可重复、可复现且更流畅的开发体验，请参阅 Nav2 文档中关于使用 [Dev Containers](../02_dev_containers/index.md) 的说明。

### Released Distribution Binaries（发行版二进制依赖构建）

要构建 Nav2，需要先构建或安装 ROS 2 以及相关开发工具，包括：`colcon`、`rosdep` 和 `vcstool`。

> **参见**  
> 关于构建或安装 ROS 2 发行版的更多信息，见官方文档：
>
> - [ROS 2 Installation](https://docs.ros.org/en/rolling/Installation.html)
> - [Install development tools and ROS tools](https://docs.ros.org/en/rolling/Installation/Alternatives/Ubuntu-Development-Setup.html#install-development-tools-and-ros-tools)

环境就绪后，克隆仓库、安装全部依赖并构建工作空间：

> **留心**  
> Nav2 的分支命名按 ROS 发行版组织；Rolling 的默认分支为 `main`。

```bash
source /opt/ros/<distro>/setup.bash
mkdir -p ~/nav2_ws/src && cd ~/nav2_ws
git clone https://github.com/ros-navigation/navigation2.git --branch $ROS_DISTRO ./src/navigation2
rosdep install -y \
  --from-paths ./src \
  --ignore-src
colcon build \
  --symlink-install
```

随后执行 `source ~/nav2_ws/install/setup.bash`，即可准备运行演示。

> **提示**  
> 更多基于发行版二进制依赖构建 Nav2 的示例，见 [distro.Dockerfile](https://github.com/ros-navigation/navigation2/blob/main/tools/distro.Dockerfile)。

### Rolling Development Source（滚动开发源码构建）

使用 rolling 开发源码构建 Nav2，与基于发行版二进制依赖构建类似；区别在于依赖也从各 ROS 相关包的主开发分支源码构建。Nav2 目前不在 Rolling 上发布二进制包，因此必须从源码构建。

> **参见**  
> 关于从源码构建 ROS 2 的更多信息：
>
> - [ROS 2 Building from source](https://docs.ros.org/en/rolling/Installation.html#building-from-source)

环境就绪后，克隆仓库并构建工作空间：

```bash
source <ros_ws>/install/setup.bash
mkdir -p ~/nav2_ws/src && cd ~/nav2_ws
git clone https://github.com/ros-navigation/navigation2.git --branch main ./src/navigation2
git clone https://github.com/ros-navigation/nav2_minimal_turtlebot_simulation.git --branch main ./src/nav2_minimal_turtlebot_simulation
rosdep install -r -y \
  --from-paths ./src \
  --ignore-src
colcon build \
  --symlink-install
```

> **注意**  
> 由于 rolling 开发源码会跟踪最新的上游 ROS 2 分支，构建偶尔可能因 ROS 2 核心包中正在进行的 ABI/API 破坏性变更而失败。若遇到构建失败，可改用 [Released Distribution Binaries](#released-distribution-binaries发行版二进制依赖构建) 方式，或向 Nav2 提交补丁。

随后执行 `source ~/nav2_ws/install/setup.bash` 即可准备演示。因缺少 `slam_toolbox` 键而产生的 rosdep 报错可以安全忽略。

> **提示**  
> 若使用 `rmw_zenoh_cpp`，并希望在没有 Zenoh router 的情况下运行测试，可通过如下方式启用隔离测试：
>
> ```bash
> colcon build --symlink-install \
>   --cmake-args -DUSE_ISOLATED_TESTS=ON
> ```

> **提示**  
> 更多基于 rolling 开发源码构建 Nav2 的示例，见 [source.Dockerfile](https://github.com/ros-navigation/navigation2/blob/main/tools/source.Dockerfile)。

### Docker Container Images

使用 Docker 容器镜像构建 Nav2，可提供可重复、可复现的环境，从而自动化并自我记录完整搭建过程。不必手动执行上文中的开发工具命令，你可以利用项目的 Dockerfile，为不同发行版构建并安装 Nav2。

> **参见**  
> 关于安装 Docker 或了解 Dockerfile：
>
> - [Docker Engine](https://docs.docker.com/engine/install)
> - [Dockerfile reference](https://docs.docker.com/engine/reference/builder)

系统就绪后，可在仓库根目录构建 Nav2 Dockerfile：

```bash
export ROS_DISTRO=rolling
git clone https://github.com/ros-navigation/navigation2.git --branch main
docker build --tag navigation2:$ROS_DISTRO \
  --build-arg FROM_IMAGE=ros:$ROS_DISTRO \
  --build-arg OVERLAY_MIXINS="release ccache lld" \
  --cache-from ghcr.io/ros-navigation/navigation2:main \
  ./navigation2
```

上述 [docker build](https://docs.docker.com/engine/reference/commandline/build/) 命令会使用指定上下文路径中的 Dockerfile 创建带标签镜像；构建期变量通过附加参数设置，例如传入一组 [colcon mixins](https://github.com/colcon/colcon-mixin-repository) 以配置工作空间构建。查看 Dockerfile 中的 `ARG` 指令可发现全部可用构建变量。该命令还指定了 [外部缓存源](https://docs.docker.com/engine/reference/commandline/build/#cache-from)，从 Nav2 的 [Container Registry](https://github.com/ros-navigation/navigation2/pkgs/container/navigation2) 拉取最新缓存镜像以加速构建。

> **提示**  
> 上述缓存镜像用于 Nav2 CI，也可与 Nav2 [Dev Containers](../02_dev_containers/index.md) 一起使用。

### Using Pre-built nav2_docker Images（使用预构建的 nav2_docker 镜像）

若希望快速上手，Nav2 通过 [nav2_docker](https://github.com/ros-navigation/nav2_docker) 仓库提供预构建 Docker 镜像。这些镜像覆盖所有活跃的 ROS 2 发行版，并提供两种变体：

- **Nightly images**：基于各发行版最新 Nav2 分支构建
- **Release images**：基于最新正式发布的 Nav2 版本构建

支持的发行版包括 Humble、Jazzy、Kilted 和 Rolling。

开发时使用预构建 nav2_docker 镜像的示例：

```bash
# 拉取发行版镜像（示例：Jazzy 1.3.1）
docker pull ghcr.io/ros-navigation/nav2_docker:jazzy-1.3.1

# 或拉取 nightly 镜像以获取最新功能
docker pull ghcr.io/ros-navigation/nav2_docker:rolling-nightly
```

你可以直接用这些镜像做开发，或在自己的 Dockerfile 中将其指定为基础镜像，用于自定义部署。

## Generate Doxygen（生成 Doxygen）

在 Nav2 仓库根目录运行 `doxygen`。它会生成包含文档的 `/doc/*` 目录。浏览器中的文档入口为 `index.html`。

## Help（帮助）

- [Build Troubleshooting Guide（构建排错指南）](01_build_troubleshooting_guide.md)

---

返回 [Development Guides](../index.md)
