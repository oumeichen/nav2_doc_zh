# API Docs（API 文档）

> 原文门户：[https://api.nav2.org](https://api.nav2.org)  
> 官网侧栏「API Docs」指向该外部站点（Doxygen / 消息接口文档），并非 docs.nav2.org 内的 Sphinx 章节。

欢迎使用 Nav2 API 文档。该站点提供多发行版下由 Doxygen 生成的 Nav2 文档，以及非官方的 ROS 2 API 文档。每个 Nav2 发行版内可查阅 C++ Doxygen，以及各 Message、Action、Service 的字段说明与代码示例。

> **提示**  
> 本仓库不镜像完整 Doxygen HTML（体量很大且随发行版更新）。请直接打开下方官方链接查阅最新 API。本地生成 Doxygen 亦可参考 [Build and Install / Generate Doxygen](../development-guides/01_build_and_install/index.md)。

## Available Distributions（可用发行版）

### Nav2 API Documentation

| 发行版 | 状态 | 说明 | 链接 |
| --- | --- | --- | --- |
| [Nav2 Humble](https://api.nav2.org/nav2-humble/html/index.html) | LTS - Maintained | ROS 2 Humble 对应 Nav2（LTS，不推荐用于新项目） | [C++ API](https://api.nav2.org/nav2-humble/html/index.html) · [Class List](https://api.nav2.org/nav2-humble/html/annotated.html) · [Actions](https://api.nav2.org/humble/actions/) · [Srvs](https://api.nav2.org/humble/srvs/) · [Msgs](https://api.nav2.org/msgs/humble/) |
| [Nav2 Jazzy](https://api.nav2.org/nav2-jazzy/html/index.html) | LTS - Active | ROS 2 Jazzy 对应 Nav2（最新且推荐的稳定版） | [C++ API](https://api.nav2.org/nav2-jazzy/html/index.html) · [Class List](https://api.nav2.org/nav2-jazzy/html/annotated.html) · [Actions](https://api.nav2.org/jazzy/actions/) · [Srvs](https://api.nav2.org/jazzy/srvs/) · [Msgs](https://api.nav2.org/msgs/jazzy/) |
| [Nav2 Kilted](https://api.nav2.org/nav2-kilted/html/index.html) | Active | ROS 2 Kilted 对应 Nav2（当前活跃发行版） | [C++ API](https://api.nav2.org/nav2-kilted/html/index.html) · [Class List](https://api.nav2.org/nav2-kilted/html/annotated.html) · [Actions](https://api.nav2.org/kilted/actions/) · [Srvs](https://api.nav2.org/kilted/srvs/) · [Msgs](https://api.nav2.org/msgs/kilted/) |
| [Nav2 Rolling](https://api.nav2.org/nav2-rolling/html/index.html) | Development | ROS 2 Rolling 对应 Nav2（推荐用于开发） | [C++ API](https://api.nav2.org/nav2-rolling/html/index.html) · [Class List](https://api.nav2.org/nav2-rolling/html/annotated.html) · [Actions](https://api.nav2.org/rolling/actions/) · [Srvs](https://api.nav2.org/rolling/srvs/) · [Msgs](https://api.nav2.org/msgs/rolling/) |

### Unofficial ROS 2 API Documentation（非官方 ROS 2 API）

| 发行版 | 状态 | 说明 | 链接 |
| --- | --- | --- | --- |
| [ROS 2 Humble](https://api.nav2.org/humble/html/index.html) | LTS | 活跃 LTS，适合生产 | [C++ API](https://api.nav2.org/humble/html/index.html) · [Class List](https://api.nav2.org/humble/html/annotated.html) |
| [ROS 2 Jazzy](https://api.nav2.org/jazzy/html/index.html) | LTS | 活跃 LTS，适合生产 | [C++ API](https://api.nav2.org/jazzy/html/index.html) · [Class List](https://api.nav2.org/jazzy/html/annotated.html) |
| [ROS 2 Kilted](https://api.nav2.org/kilted/html/index.html) | Non-LTS | 活跃发行版，适合新项目 | [C++ API](https://api.nav2.org/kilted/html/index.html) · [Class List](https://api.nav2.org/kilted/html/annotated.html) |
| [ROS 2 Rolling](https://api.nav2.org/rolling/html/index.html) | Development | 开发发行版，含前沿特性 | [C++ API](https://api.nav2.org/rolling/html/index.html) · [Class List](https://api.nav2.org/rolling/html/annotated.html) |

## Resources（相关资源）

- [ROS 2 Official Documentation](https://docs.ros.org/)
- [Rclcpp GitHub Repository](https://github.com/ros2/rclcpp)
- [Nav2 GitHub Repository](https://github.com/ros-navigation/navigation2)
- [Nav2 Project](https://nav2.org/)
- [Nav2 Docs](https://docs.nav2.org/)

## 本仓库相关 API 译文

- [Simple Commander API（Python）](../commander-api/index.md)
- [Migration Guides](../migration-guides/index.md)（含历次 API 变更说明）
