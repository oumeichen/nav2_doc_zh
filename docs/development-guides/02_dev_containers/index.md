# Dev Containers

> 原文：[Dev Containers](https://docs.nav2.org/development_guides/devcontainer_docs/index.html)  
> 所属：[Development Guides](../index.md)

你可以使用 Dev Container 来构建项目，以获得更流畅的搭建体验。这意味着你可以使用与团队其余成员以及 Continuous Integration（CI）工作流相同的工具与依赖，而无需担心在宿主机上安装依赖。此外，Dev Container 还能方便地在本地与远程开发环境（例如 GitHub Codespaces）之间切换。

> **参见**  
> 关于 Dev Containers 的更多信息：
>
> - [Development Containers](https://containers.dev/) — 用开发专用内容与设置增强容器的开放规范
> - [Developing inside a Container](https://code.visualstudio.com/docs/remote/containers) — 如何使用 Visual Studio Code 在 Docker 容器内开发
> - [GitHub Codespaces overview](https://docs.github.com/en/codespaces/overview) — 托管在云端的开发环境

## What, Why, How?（是什么、为什么、怎么用）

下面简要说明 Dev Container 是什么、为何使用，以及如何工作。

> **提示**  
> 下文假设使用 VS Code，但同样适用于其他工具与服务，包括其他 CLI、IDE 等，例如：
>
> - [Dev Container CLI](https://github.com/devcontainers/cli) — 开放规范的参考实现
> - [JetBrains Space | Develop in Dev Environment](https://www.jetbrains.com/help/space/develop-in-a-dev-environment.html) — 在 JetBrains 产品中使用 Dev Container
> - [Supporting tools](https://containers.dev/supporting) — 支持开发容器规范的工具与服务列表

### What is a Dev Container?

Dev Container 是一个包含开发本项目所需全部工具与依赖的 Docker 容器。它运行在自包含环境中，并与其他容器及宿主机隔离。因此，无论宿主机操作系统如何，你都能可靠地为本项目（尤其是 ROS 所面向的 Linux 发行版）进行开发。

### Why use a Dev Container?

Dev Container 提供通用且一致的开发环境，确保团队成员使用相同的工具与依赖。它也便于在项目之间切换，因为每个项目可以使用不同的容器。若你同时参与多个项目，且它们使用同一工具/依赖的不同版本（例如不同版本的 ROS），这一点尤其有用。

### How do Dev Containers work?

当你在 VS Code 中打开项目时，VS Code 会检查项目根目录下 `.devcontainer` 文件夹中的 Dev Container 配置。若找到配置，可能会提示你在容器中重新打开项目。若选择这样做，它会启动容器、连接到容器，并将项目文件夹挂载进容器。随后你可以像在本地一样在容器中使用 VS Code。在设置容器时，VS Code 还会尝试透传本地环境中有用的部分，例如 git 用户配置、X11 socket 等。

这与早期用于定制并运行开发用 Docker 容器的工具十分相似：

- [rocker | ROS + Docker](https://github.com/osrf/rocker) — 以叠层与便捷选项（如 GUI 等）运行 Docker 容器的工具；由 [Open Robotics](https://www.openrobotics.org/) 开发
- [ADE Development Environment](https://ade-cli.readthedocs.io/en/latest/) — 基于 Docker 的模块化工具，确保开发者拥有通用一致的开发环境；由 [Apex.AI](https://www.apex.ai/) 开发

## Prerequisites（前置条件）

要使用 Dev Container，你需要：

- 在宿主机上安装并运行 [Docker Engine](https://docs.docker.com/engine/install/)
- 在任意远程机器上安装 [Visual Studio Code](https://code.visualstudio.com/)
- 在 VS Code 中安装 [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) 扩展

> **注意**  
> 也可以直接从项目仓库使用 GitHub Codespaces，或其他远程宿主机：
>
> - [Creating a codespace for a repository](https://docs.github.com/en/codespaces/developing-in-codespaces/creating-a-codespace-for-a-repository?tool=webui) — 通过 GitHub CLI、VS Code 或 Web 浏览器为仓库创建 codespace
> - [Develop on a remote Docker host](https://code.visualstudio.com/remote/advancedcontainers/develop-remote-host) — 如何通过 SSH 隧道或 TCP socket 将 VS Code 连接到远程 Docker 主机

## Getting started（开始使用）

开始使用 Dev Container 非常简单：在 VS Code 中打开项目后，按通知提示在容器中重新打开，或显式打开命令面板（`Ctrl+Shift+P`）并选择 `Remote-Containers: Reopen in Container`。这将创建新容器，安装项目默认 `.devcontainer/devcontainer.json` 配置文件中指定的扩展，并将项目根目录挂载为工作区文件夹。容器创建完成后，VS Code 会连接到它，你就可以开始开发。

> **提示**  
> 点击 VS Code 中的 `Starting Dev Container (show log)` 通知，可实时观察创建过程；在命令面板中输入 `Dev Containers: Show Log`，可列出所有可用于稍后查看这些日志的命令。

在等待首次设置时，不妨稍作休息、喝杯咖啡，或继续阅读后续指南，了解如何创建与使用 Dev Container，以及如何在无头开发环境中可视化并利用图形界面。

- [Dev Container Guide（Dev Container 指南）](01_devcontainer_guide.md) — 如何使用 Dev Container 及相关工具开发 Nav2

## Security（安全）

> **警告**  
> 在启动派生的 Dev Container 之前，请确保你信任工作区的作者与内容。

使用 Dev Container 时需谨慎：它们功能强大，也可能带来安全风险——IDE 扩展为自动化与便利所支持的任意代码执行能力，本质上也可被滥用。启动 Dev Container 前，请确保信任工作区及其作者。例如，在审查 pull request 时，确认补丁是良性的，且未引入恶意代码。尽管在编译与运行打过补丁的代码时本就需要保持警惕，但当容器具有提升权限或文件系统访问时，这种审慎尤为重要。

> **参见**  
> 关于信任工作区与扩展的更多信息：
>
> - [Workspace Trust](https://code.visualstudio.com/docs/editor/workspace-trust) — VS Code 关于信任与配置工作区的用户指南

---

返回 [Development Guides](../index.md) · 下一篇：[Dev Container Guide](01_devcontainer_guide.md)
