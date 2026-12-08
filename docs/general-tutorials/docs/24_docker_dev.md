# Docker 开发：从零到精通

> 原文：[Docker for Development: Zero to Hero](https://docs.nav2.org/tutorials/docs/docker_dev.html)  
> 所属：[General Tutorials](../index.md)

## 概述

本教程是从第一次使用 Docker 到可用于 ROS 2 应用开发与测试的命令与流程的动手 walkthrough。绝非 exhaustive 介绍，但应帮助你将日常开发与测试流程从零建立起来。若已了解 Docker 基础，可跳至开发与部署相关章节。附录中还有适用于 Nav2 开发或其容器化部署的 Docker 镜像集。相同流程模板也可用于其他公司应用与项目。

其他有用资源：

- [Articulated Robotics](https://www.youtube.com/watch?v=XcJzOYe3E6M) 四部分 Docker 视频系列，涵盖不同细节与侧重点
- [Docker Documentation](https://docs.docker.com/) 全面信息
- [OSRF DockerHub](https://hub.docker.com/_/ros/) 含各 ROS 发行版与安装包的 docker 镜像，及其 [源码镜像](https://github.com/osrf/docker_images/tree/master/ros)

## 预备知识

Docker 是用于在隔离环境（称为 container）中构建、部署、测试及处理软件的工具。与 VM 不同，它共享宿主操作系统的 Linux 内核，启动更快且可共享宿主资源。在该隔离环境中构建或部署软件，可确保许多用户、机器人或服务器在多个实例上运行相同版本软件。它提供可控、可复现的环境，可在其他开发者机器上复现，甚至可在与当前计算机不同的（基于 Linux 的）操作系统中工作。例如，可在 Nvidia Jetson Jetpack 5.1（20.04 变体）上运行包含 ROS 2 Humble 的 22.04 Docker 容器，并将该容器部署到机器人 fleet。

在常见 Docker 术语中，image 是构建好的 `Dockerfile`，可用于创建 containers。因此 containers 是 docker image 的自包含、可运行实例。`Dockerfile` 是一组指令，说明如何构建 image 以创建某种工作环境——通常包含要在该环境中部署的应用。Dockerfile 指令集有多种选项，例如：

- `ARG`：获取构建时参数
- `FROM`：指定构建所基于的基础 image
- `RUN`：运行特定命令
- `WORKDIR`：设置工作目录
- `COPY`：复制文件或目录
- `ENV`：设置环境变量

多数含义直观，可参阅 Docker 文档了解更多及完整集合。

两个值得强调的特殊命令是 `CMD` 与 `ENTRYPOINT`，常见于许多 `Dockerfile` 底部：

- `ENTRYPOINT`：容器启动时执行的命令，不可覆盖
- `CMD`：容器启动时执行的命令，可覆盖

在 ROS Docker 容器语境中，这些会创建 bash 会话并执行 `ros_entrypoint.sh` 脚本。该脚本仅为你的发行版 source ROS 环境 `/opt/ros/.../setup.bash`，打开容器即可使用。也可用于更高级用途，如运行应用或触发其他事件。

## 重要 Docker 命令

同样非 exhaustive，在继续前须讨论几个 docker 命令行命令。还有许多其他命令，但以下是本 walkthrough 将使用且日常最常用的基本命令。教程中会逐步介绍各命令的重要选项标志，现在先谈基础：

- `docker run`：运行给定 docker image 以创建 container
- `docker build`：构建 Dockerfile 以创建 image
- `docker pull / push`：从其他位置拉取 docker image 或将构建的 image 推送到其他位置
- `docker stop / kill`：停止或 kill 运行中的 docker container
- `docker ps`：列出当前运行的 docker 容器
- `docker attach`：将终端 attach 到后台运行的 docker container
- `docker exec`：在指定 container 中执行命令
- `docker images`：列出本机已拉取或构建的 containers

## 探索第一个 Container

从获取最新 ROS 2 Rolling 开始本教程。使用 OSRF DockerHub 服务器，可拉取多种 ROS 2 docker 镜像而无需自行创建 Dockerfile 或构建。

```
sudo docker pull osrf/ros:rolling-desktop-full

```

随后应看到 image 以多层拉取并最终返回终端。

```
steve@reese:~$ sudo docker pull osrf/ros:rolling-desktop-full
rolling-desktop-full: Pulling from osrf/ros
31bd5f451a84: Already exists
d36cae3fb404: Already exists
8d68f36a56a7: Already exists
299f725c4bf1: Already exists
6e16227afc48: Already exists
02457a85146c: Downloading   83.7MB/106.5MB
fe0cbdee2808: Download complete
4b4dbddf506a: Downloading  92.86MB/98.14MB
0da90b52c355: Download complete
64de492566b2: Download complete
167d95ac0fce: Download complete
e727072615d0: Downloading  82.61MB/809.8MB
d15e176ed0af: Waiting

```

若尝试将该 image 作为 container（image 的实例）运行：

```
sudo docker run osrf/ros:rolling-desktop-full

```

应看到运行约一秒后终端退出。成功了！但……不太有用，对吧？ROS 2 Docker 镜像的 `ENTRYPOINT` 仅 source ROS 2 安装，程序随即完成返回。若要在该环境中做有用的事，须打开交互式终端会话，使用 `-it` 标志即可：

```
sudo docker run -it osrf/ros:rolling-desktop-full

```

现在应看到终端打开，提示符为 `root@<some hash>:/#`。这就是 docker container。四处看看，应像普通 Linux OS。进入 `/opt/ros/rolling` 应很熟悉！

若打开新终端运行 `sudo docker ps`，应看到系统上有一个 container 实例在运行。该 container 的 ID 应与命令提示符中的 hash 一致。前面提到容器启动时会自动 source ROS 安装，因此应能立即试用：

```
echo $ROS_DISTRO  # --> rolling
ros2 run demo_nodes_cpp talker # --> [INFO] [1707513434.798456374] [talker]: Publishing: 'Hello World: 1'
touch navigator_dockerlayer.txt
l # <-- you should see this file

```

很好！一切正常。若退出交互会话（输入 `exit`），应回到本机。在第二个终端重新运行 `sudo docker ps`，容器列表应为空，因为 container 不再运行。要查看全部 containers（含已退出的），可用 `-a` 标志：

```
steve@reese:~$ sudo docker ps -a
CONTAINER ID   IMAGE                           COMMAND                  CREATED         STATUS                          PORTS     NAMES
7ec0e0b7487f   osrf/ros:rolling-desktop-full   "/ros_entrypoint.sh …"   5 minutes ago   Exited (0) About a minute ago             strange_tesla
9ccd97ac14f9   osrf/ros:rolling-desktop-full   "/ros_entrypoint.sh …"   7 minutes ago   Exited (0) 7 minutes ago                  zen_perlman

```

可见 container 成功退出。若再次运行 docker image，不带 `-a` 时应重新出现在列表中：

```
sudo docker run -it osrf/ros:rolling-desktop-full

```

在此 container 中 `ls`——糟糕！`navigator_dockerlayer.txt` 文件不见了！这完全在预期内。退出 container 后，该 image 实例被销毁——永不再见。再次运行 image 时，生成的是全新的干净实例。Nothing persists。理解这一点对后续很重要。开发时，误按按钮可能丢失一天工作，是 nightmare fuel；部署时则是 blessing，可干净重启，无上次失败会话的 artifacts，从干净 slate 开始。教程后面会讨论如何在会话间持久化数据，勿惧！

新 container 仍打开时，探索如何跨多个终端使用同一 container。若在两个终端各运行 `docker run`，会创建两个彼此隔离的 container。须在 container 中打开新会话。查看终端 hash 或 `sudo docker ps` 获取 ID，用 `exec` 在 container 中执行 `bash` 命令：

```
sudo docker exec -it bce2ad161bf7 bash  # <-- use your ID

```

这会打开 container 的新交互会话并 `exec` `bash` 以提供 shell（Dockerfile 的 `CMD` 为 spin up 终端做同样的事）。由于不是新 spin up 的 container，`ENTRYPOINT` 脚本未运行。若再运行 talker demo，找不到 `ros2` 命令。只需 source `/opt/ros/rolling/setup.bash` 即可。

在 container 的任一终端会话中创建新文件，另一终端应能看到，因为是同一 container！

```
touch navigator_alligator.txt
ls # <-- see the new file
# move to the other terminal
ls # <-- also see new file

```

两个 container 终端都打开时，可运行经典 talker/listener demo。在两个终端各运行：

```
ros2 run demo_nodes_cpp talker
ros2 run demo_nodes_py listener

```

若在计算机上打开第三个终端运行 `ros2 topic list`，会明显缺少话题：

```
steve@reese:~$ ros2 topic list
/parameter_events
/rosout

```

为何？container 与宿主系统隔离，container 内发生的事目前对本机不可用。退出两个 container 终端实例（`exit`），讨论更多有用的 `docker run` 标志。这次要将 ROS 暴露给更广系统，包括宿主计算机，使用 `--net=host` 标志，网络与宿主系统（即你的计算机）一致：

```
sudo docker run -it --net=host osrf/ros:rolling-desktop-full

```

在此会话中运行 talker `ros2 run demo_nodes_py talker`，现在应能从宿主计算机订阅！

```
steve@reese:~$ ros2 topic echo /chatter
data: 'Hello World: 0'
---
data: 'Hello World: 1'
---
data: 'Hello World: 2'
---

```

讨论如何让 container 在交互终端会话之外运行更久。许多原因需要 container 在你之后或后台运行，因此有 `-d` 或 detached 标志。先用 `sudo docker ps` 显示无 container 运行，再用该标志启动新 container：

```
sudo docker run -it --net=host -d osrf/ros:rolling-desktop-full

```

命令运行片刻后返回。`sudo docker ps` 应显示有 container 运行。复制 container ID 后可 `attach`：

```
sudo docker attach e1d7e035a824  # <-- use your ID

```

现在应在终端会话中。完成工作后若需停止 container，可像本教程一直做的那样 `exit`，也会停止 container。若希望 leave container 运行，可用 Control+P+Q 退出但保持 container 运行。无论哪种情况，都可用 `ps` 验证。若 leave 运行且现在想外部停止，可如下操作，退出可能需要片刻：

```
sudo docker stop e1d7e035a824  # <-- use your ID

```

最后，`docker images` 用于列出已构建或拉取、可供使用的 docker images。该列表会随时间增长，是查看可用资源的 useful 方式：

```
steve@reese:~$ sudo docker images
REPOSITORY   TAG                    IMAGE ID       CREATED        SIZE
osrf/ros     rolling-desktop-full   7cd0c5068235   6 days ago     3.86GB

```

> **注意**  
> 若出现 Failed to create Shared Memory Manager 或类似错误，使用 `--shm-size=100mb` 增大 container 内共享内存缓冲区。

## 理解 ROS Docker 镜像

了解 Docker 基本特性并探索 Rolling Desktop Full container 后，更详细了解 ROS 中可用的 Docker 镜像。OSRF 在 DockerHub 托管含所有 ROS 发行版镜像的服务器，可 pull 使用。每个发行版有几种变体：

- `ros-core`：仅含 ROS 核心通信协议与工具
- `ros-base`：含 `ros-core` 及 pluginlib、bond、actions 等核心工具
- `perception`：含 `ros-base` 及 image common、pipeline、laser filters、laser geometry、vision opencv 等
- `desktop`：含 `ros-base` 及 tutorials、lifecycle、rviz2、teleop、rqt
- `desktop-full`：含 `desktop`、`perception` 与 simulation

与 `apt install ros-rolling-desktop-full` 相同，只是 container 形式。各 container 用 `FROM` 在前一个基础上构建，并安装所述二进制。选用取决于应用与需求，但 `osrf/ros:<distro>-ros-base` 是开发与部署的良好默认。本教程使用 desktop-full 以便内置 rviz2 等。

可像之前一样 pull 使用，例如：

```
sudo docker pull ros:rolling-ros-base
sudo docker pull osrf/ros:humble-desktop

```

注意部分 container 需要 `osrf/` 前缀，部分不需要。`osrf/` 镜像由 osrf 发布，无前缀的属于官方 docker 库。一般而言，desktop 安装用 `osrf/`，ros core 与 base 不用。

## 基于 Docker 的开发

如前所述，在 Docker container 中创建并修改的文件在 container 退出后不持久。若希望开发工作在镜像间持久， wise 在运行 container 时 mount volume。简单说就是将宿主上给定目录链接到 container，以便在 container 内读、改、删并反映到外部。这样即使关闭 container，工作也会像未用 container 开发一样保存在本地文件系统。awesome 特性是：可在某 container 中 build 工作空间、销毁该 container，之后在新 container 实例中继续开发并 rebuild，前提是 (1) 两次使用相同 image 且 (2) container 内 mount 位置每次相同。

使用 `-v` 标志（volume）实现。形式为 `-v what/local/dir:/absolute/path/in/container`。在工作空间根目录启动 container 时，以下命令会 launch docker container、共享宿主网络，并将工作空间（`.`）放入 container 的 `/my_ws_docker` 目录：

```
sudo docker run -it --net=host -v .:/my_ws_docker  osrf/ros:rolling-desktop-full

ls
cd my_ws_docker
touch navigator_activator.txt

```

在另一终端打开工作空间，应看到该文件反映在本机！在 docker container 中运行 rosdep 安装依赖后，应能 build 工作空间：

```
apt update
rosdep init
rosdep update
rosdep install -r -y --from-paths . --ignore-src
colcon build

```

现在可用 VSCode 或喜欢的编辑器修改代码，container 内 build 与测试会反映变更！若使用多个 ROS 发行版或宿主 OS 不原生支持的发行版（如 Nvidia Jetson Jetpack 5.1 上的 Humble）尤其 powerful。但每次 spin up 新 container 手动安装所有依赖会烦人，因此在提供的 ROS Docker 镜像之上 build 自定义开发 image 很有用，包含 build 应用所需的包与环境，这样可立即进入 container 开始 build。

### 构建开发 Image

构建新 container 很容易。Docker 镜像的组织说明在 `Dockerfile` 中。通常以 `FROM` 导入设置起始 container。本例为 ROS 2 Rolling image。然后运行一系列 `RUN` 命令设置依赖，以便 launch container 时可用。在 `附录` 中有可用于 Nav2 开发的示例开发 image。它以 Rolling `ros-base` 开始，下载 Nav2，并对其包运行 rosdep 安装所有依赖。这些步骤完成后，image 已 setup 好，之后任何 Nav2 build 都可立即开始。

使用 `docker build` 构建该 image：

```
sudo docker build -t nav2deps:rolling .

```

其中 `-t` 设置 container 的 tagged 名称供后续使用。请注意，尽管 install 与 build 空间会反映到宿主工作空间，在 docker container 内编译的无法在本地运行。该示例开发 image 还会 upgrade 包，破坏 system 与 `ros-base` 安装包的严格版本控制。部署场景须确保所有包版本相同——但对 ROS 2 Rolling，因 live 开发 ABI/API 不承诺稳定，upgrade  useful 以便源码针对最新 build。

### 从 Docker 进行可视化

跳读至此者可能注意到，启动涉及 GUI 的应用（RQT、Rviz2、Gazebo）会崩溃且从不出现。Docker 隔离不仅是网络，还包括可视化等资源。因此须 specifically 启用 GUI 在屏幕上显示的 carve out：

- `--privileged`：绕过许多将 container 与宿主隔离的检查。hammer 砸开隔离。
- `--env="DISPLAY=$DISPLAY"`：设置 GUI 使用的 display
- `--volume="${XAUTHORITY}:/root/.Xauthority"`：从 XServer 获取图形显示的重要信息

综合起来，应能在 docker container 内打开 rviz2！

```
sudo docker run -it --net=host --privileged \
    --env="DISPLAY=$DISPLAY" \
    --volume="${XAUTHORITY}:/root/.Xauthority" \
    osrf/ros:rolling-desktop-full

```

```
rviz2

```

若仍有错误，请查阅文档找正确 flags（即使 copy+paste，找可用组合不应超过 10 分钟）。若在 Nvidia Jetson 硬件上，参考其 Jetpack 版本文档找正确 flags 集。

## 基于 Docker 的部署

不赘述细节，Docker 不仅用于开发，也用于应用部署。可在机器人、云服务器等运行 image 实例，作为自包含 micro-service 或机器人应用系统。

通常将 `ENTRYPOINT` 设为 launch 脚本，启动并运行应用的服务器。例如可用 `附录` 中的部署 image，以 `ENTRYPOINT` launch 根机器人导航 launch 文件 `tb3_simulation_gazebo_launch.py` 或类似。甚至可用 `systemd` 在 bringup 时 launch container，使应用在系统启动时自动 containerized 启动。

## 结论

结束时你应能够：

- Pull 任意 ROS 发行版的官方 ROS 2 docker 镜像并选择适合需求的 image 类型
- 理解 ROS 2 docker container 的格式及 `Dockerfile` image 描述的核心部分
- 理解 Docker 的文件系统与网络隔离——以及如何在开发重要用例中 bypass
- 将 docker container detach 用于长时间运行进程
- 将开发工作空间 mount 到 container 中工作
- 在 ROS 之上 build 自有 docker image 以满足开发依赖与 setup
- 在 docker 中进行 GUI 可视化与仿真

此时 `--privileged` 标志确实是 real hammer。若想避免，可找出可视化所需的各个区域逐一启用。另 `--privileged` 也便于通过启用宿主 OS 处理输入的接口来运行 joystick、传感器等硬件接口。生产环境若不能用 hammer，可能需要 dig into 系统，仅放行硬件所需接口。

潜在后续步骤：

- 设置配置文件隐藏所有 docker run 参数以便开发
- 设置 bash 脚本启用多种 docker run 配置并执行 run
- 了解更多 Docker 选项与特性，如 [compose](https://docs.docker.com/compose/)、将自有 container push 到 DockerHub、版本控制 image
- 限制与调节宿主资源利用
- [配置计算机](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)以避免每条 docker CLI 命令都用 `sudo`
- 考虑生产因素如 build cache 管理、安全、multi-stage builds 等以充分利用 Docker

希望这足以帮你起步！

—— 你的友好 Neighborhood Navigators

## 附录

### Nav2 开发 Image

该 container 下载但不安装 Nav2。它 pull 依赖，运行该 container 时获得在任何 ROS 2 发行版（含 Rolling）上立即开始 build 与使用 Nav2 所需的一切。

```
ARG ROS_DISTRO=rolling
FROM ros:${ROS_DISTRO}-ros-core

RUN apt update \
    && DEBIAN_FRONTEND=noninteractive apt install -y --no-install-recommends --no-install-suggests \
  ros-dev-tools \
  wget

WORKDIR /root/nav2_ws
RUN mkdir -p ~/nav2_ws/src
RUN git clone https://github.com/ros-navigation/navigation2.git --branch main ./src/navigation2
RUN rosdep init
RUN apt update && apt upgrade -y \
    && rosdep update \
    && rosdep install -y --ignore-src --from-paths src -r

```

### Nav2 部署 Image

该 image 下载并安装 Nav2（Rolling；从源码）或安装（从二进制），形成运行 Nav2 所需的一切自包含 image。此后可前往 [Getting Started](https://docs.nav2.org/getting_started/index.html#getting-started) 测试！

```
ARG ROS_DISTRO=rolling
FROM ros:${ROS_DISTRO}-ros-core

RUN apt update \
    && DEBIAN_FRONTEND=noninteractive apt install -y --no-install-recommends --no-install-suggests \
  ros-dev-tools \
  wget

# For Rolling or want to build from source a particular branch / fork
WORKDIR /root/nav2_ws
RUN mkdir -p ~/nav2_ws/src
RUN git clone https://github.com/ros-navigation/navigation2.git --branch main ./src/navigation2
RUN rosdep init
RUN apt update && apt upgrade -y \
    && rosdep update \
    && rosdep install -y --ignore-src --from-paths src -r
RUN . /opt/ros/${ROS_DISTRO}/setup.sh \
    && colcon build --symlink-install

# For all else, comment the above Rolling lines and replace with below
# RUN rosdep init \
#     && apt update && apt upgrade -y \
#     && rosdep update \
#     && apt install -y \
#         ros-${ROS_DISTRO}-nav2-bringup \
#         ros-${ROS_DISTRO}-navigation2 \
#         ros-${ROS_DISTRO}-turtlebot3-gazebo

```
