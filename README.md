参考仓库：https://github.com/santaSunRay/nav2-docs-zh。
建议直接下载根目录下的nav2-docs-zh.pdf

# Nav2 中文参考文档

[![Nav2](https://img.shields.io/badge/Nav2-ROS%202-blue)](https://docs.nav2.org/)
[![Docs](https://img.shields.io/badge/docs-Chinese-brightgreen)](./docs/overview.md)
[![Source](https://img.shields.io/badge/upstream-docs.nav2.org-orange)](https://docs.nav2.org/)

> ROS 2 Navigation（Nav2）官方文档的**中文参考译文**，目录顺序与 [docs.nav2.org](https://docs.nav2.org/) 侧栏对齐。  
> 参数名、YAML、API、代码块保持英文，便于对照源码。

## 快速开始

```bash
git clone https://github.com/santaSunRay/nav2-docs-zh.git
cd nav2-docs-zh
```

直接阅读 [`docs/`](./docs/)，或使用 MkDocs 本地预览：

```bash
pip install mkdocs-material
mkdocs serve
```

## 文档目录

| 章节 | 路径 |
|------|------|
| 00 Overview | [docs/overview.md](./docs/overview.md) |
| 01 Getting Started | [docs/getting-started/](./docs/getting-started/) |
| 02 Development Guides | [docs/development-guides/](./docs/development-guides/) |
| 03 Navigation Concepts | [docs/concepts/](./docs/concepts/) |
| 04 Setup Guides | [docs/setup-guides/](./docs/setup-guides/) |
| 05 Robots Using | [docs/robots/](./docs/robots/) |
| 06 ROSCon Talks | [docs/roscon-talks/](./docs/roscon-talks/) |
| 07 General Tutorials | [docs/general-tutorials/](./docs/general-tutorials/) |
| 08 Plugin Tutorials | [docs/plugin-tutorials/](./docs/plugin-tutorials/) |
| 09 Configuration Guide | [docs/configuration-guide/](./docs/configuration-guide/) |
| 10 Tuning Guide | [docs/tuning-guide/](./docs/tuning-guide/) |
| 11 Navigation Plugins | [docs/navigation-plugins/](./docs/navigation-plugins/) |
| 12 Migration Guides | [docs/migration-guides/](./docs/migration-guides/) |
| 13 Simple Commander API | [docs/commander-api/](./docs/commander-api/) |
| 14 API Docs | [docs/api-docs/](./docs/api-docs/) |
| 15 Roadmaps | [docs/roadmaps/](./docs/roadmaps/) |

当前收录约 **119** 篇 Markdown。树状入口见 [docs/README.md](./docs/README.md)。

## 推荐阅读路线

1. [Overview](./docs/overview.md) → [Getting Started](./docs/getting-started/index.md)
2. [Navigation Concepts](./docs/concepts/index.md)
3. [Setup Guides](./docs/setup-guides/index.md)
4. [General Tutorials](./docs/general-tutorials/index.md) / [Plugin Tutorials](./docs/plugin-tutorials/index.md)
5. [Configuration](./docs/configuration-guide/index.md) → [Tuning](./docs/tuning-guide/index.md)
6. [Plugins](./docs/navigation-plugins/index.md) → [Commander API](./docs/commander-api/index.md) → [Migration](./docs/migration-guides/index.md)

## 仓库结构

```text
nav2-docs-zh/
├── README.md
├── LICENSE
├── NOTICE
├── CONTRIBUTING.md
├── mkdocs.yml
├── docs/                 # 全部中文文档
└── assets/               # 可选本地图片（默认不提交大图）
```

## 图片说明

正文图片引用官方 `rolling` 文档中的对应资源。官网改版后，旧 `_images/<filename>` 路径已失效，现按页面资源目录引用：

```text
https://docs.nav2.org/rolling/<page-path>/assets/<filename>
```

仓库保持轻量，无需提交数百 MB 静态资源。

## 声明

- 原文版权归 [Open Navigation / Nav2](https://docs.nav2.org/) 及相关贡献者所有。
- 本仓库为**学习用中文参考译文**，不替代官方文档；冲突以官网为准。
- 欢迎 Issue / PR 勘误，见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 相关链接

- 本仓库：https://github.com/santaSunRay/nav2-docs-zh
- 官方文档：https://docs.nav2.org/
- API 文档：https://api.nav2.org/
- Nav2 源码：https://github.com/ros-navigation/navigation2
- 译者博客：[Ray.so @ CSDN](https://blog.csdn.net/rayso9898)

## License

见 [LICENSE](./LICENSE) 与 [NOTICE](./NOTICE)。
