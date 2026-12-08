# Dev Container 指南（Dev Container Guide）

> 原文：[Dev Container Guide](https://docs.nav2.org/development_guides/devcontainer_docs/devcontainer_guide.html)  
> 上级文档：[Dev Containers](../index.md)

本指南将带你完成为本项目创建和使用 Dev Container 的全过程。下文各小节会对流程中的各个环节做更详细的说明；你不必通读全文即可上手，但若希望了解 Dev Container 的工作原理，或如何针对个人工作流进行定制与优化，建议完整阅读。

## 创建 Dev Container

在创建 Dev Container 之前，你需要先选定要使用的具体配置。默认会选用 `.devcontainer/devcontainer.json`；你也可以在 `.devcontainer/` 目录下选择任意其他 `devcontainer.json` 文件。此类配置可以嵌套，以便进一步定制——例如针对 Dockerfile 中的不同阶段、覆盖合并后的元数据或默认属性，或添加额外扩展与替代命令。

> **参见**  
> `devcontainer.json` 配置格式的规范、参考与 JSON Schema 见：
>
> - [Specification（规范）](https://containers.dev/implementors/spec)
>   - Development Container Specification
> - [Reference（参考）](https://containers.dev/implementors/json_reference)
>   - Metadata and properties reference
> - [Schema（模式）](https://containers.dev/implementors/json_schema)
>   - JSON schema for `devcontainer.json`

### 构建镜像

首次创建 Dev Container 时，所依赖的工具或服务会下载并构建运行容器所需的 Docker 镜像。这包括拉取项目 Dockerfile 中 `FROM` 引用的父镜像，以及所选 `devcontainer.json` 里通过 `cacheFrom` 声明的标签或层。该过程可能耗时较长，但通常只需执行一次——除非相关层在镜像仓库中更新并推送后，才需要重新构建。

就本项目而言，默认的 `devcontainer.json` 指向项目根 Dockerfile 中的 `dever` 阶段；该阶段包含便于开发的工具（例如 bash 自动补全）。`dever` 阶段又基于 `builder` 阶段构建，后者仅包含编译项目所需的依赖，并与项目 CI 复用同一套环境。例如，`dever` 阶段会修改 `/etc/bash.bashrc`，自动 source underlay 工作空间中的 `install/setup.bash`，确保所有 VS Code 扩展在正确环境中加载，同时避免安装与启动过程中的竞态条件。

为加快首次构建，系统会通过拉取项目 CI 使用的同一镜像标签（托管于镜像仓库）来缓存 `builder` 阶段的镜像层。这样本地 Dev Container 能尽可能贴近 CI 环境，并复用 CI 预先完成的工作；同时你仍可修改项目 Dockerfile 并重建容器，而无需为了本地改动去更新 CI 镜像。

> **参见**  
> 关于项目 CI 及相关 Docker 镜像仓库的更多说明：
>
> - [Chronicles of Caching and Containerising CI for Nav2](https://vimeo.com/649647161/5b0c278e6c)
>   - ROS World 2021 视频演讲 — Ruffin White

目标阶段的基础镜像构建完成后，工具或服务还可能向镜像追加额外层，例如安装 [features（特性）](https://containers.dev/features) 或其他定制项。对 VS Code 而言，还包括为后续安装的扩展做文件缓存。自定义镜像就绪后，即用于启动 Dev Container。

### 启动容器

首次创建 Dev Container 时，工具或服务会执行所选 `devcontainer.json` 中定义的一系列命令。这可能需要一些时间，但通常只需执行一次——除非容器被重建（例如更新了 Dockerfile、基础镜像或 `.devcontainer/` 配置）。

就本项目而言，默认 `devcontainer.json` 会执行 `onCreateCommand`，对项目的 overlay 工作空间进行 colcon cache、clean 和 build。这样工作空间会预编译并就绪，同时确保项目源码的变更能在容器中体现。适用于：

- **IntelliSense**
  - 使 VS Code 扩展能解析自动生成的代码
  - 适用于定义 message 与 service 文件的 ROS package
  - 对代码建模、跳转与语法高亮必不可少
- **Caching（缓存）**
  - 使 Codespace Prebuilds 能缓存工作空间产物
  - 适用于缩短新建 Codespaces 的启动时间
  - 有助于控制 CPU 与存储带来的成本

在 colcon 工作空间构建的同时，VS Code 会并行安装指定的扩展与设置。接下来执行 `updateContentCommand`，该命令在容器每次启动或重启时都会重新运行。对本项目而言，它会再次 clean 并 build 同一 colcon 工作空间，但仅针对 colcon cache 根据 `onCreateCommand` 期间初始化的 lockfile 检测到的失效 package。这种缓存行为也复现了项目的 CI 工作流。适用于：

- **Branching（分支切换）**
  - 在分支间切换时缓存工作空间产物
  - 适用于审阅 pull request 而无需重建整个容器
  - 有助于缩短新建 Codespaces 的启动时间

> **留心**  
> 以下 colcon 动词扩展的更多文档：
>
> - [colcon-cache](https://github.com/ruffsl/colcon-cache)
>   - 用于缓存 package 处理过程的 colcon 扩展
> - [colcon-clean](https://github.com/colcon/colcon-clean)
>   - 用于清理 package 工作空间的 colcon 扩展

最后执行 `postCreateCommand`，它同样在容器每次启动或重启时运行。对本项目而言，该命令会对用户环境做少量收尾调整，以改善开发体验。

为加快后续启动，挂载到容器的 volume 会持久保存 ccache 与 colcon 工作空间，环境变量也已通过 [colcon mixins](https://github.com/colcon/colcon-mixin-repository) 启用 [ccache](https://ccache.dev/)。这些 volume 使用 [`devcontainerId`](https://containers.dev/implementors/json_reference/#variables-in-devcontainerjson) 变量命名，在 Docker 主机上唯一标识该 Dev Container，便于在重建后仍指向同一标识。适用于：

- **Caching（缓存）**
  - 使 colcon 工作空间与 ccache 在容器重建之间保持持久
  - 适用于修改 Dev Container 配置文件时避免重新编译
  - 便于快速定制镜像或 features，而无需从零重建

> **提示**  
> 尽管这些 volume 名称唯一，你仍可在本地重命名，以便更好地组织或区分进行中的工作。例如，在 volume 名称后追加分支名，以便在 pull request 与已缓存的 colcon 工作空间之间快速切换。

此外，容器可被赋予 [privileged（特权）](https://docs.docker.com/engine/reference/commandline/run/#privileged) 与非默认 [Linux capabilities](https://docs.docker.com/engine/reference/run/#runtime-privilege-and-linux-capabilities)，并以 [host](https://docs.docker.com/network/host/) 网络模式及 [IPC](https://docs.docker.com/engine/reference/run/#ipc-settings---ipc)、[PID](https://docs.docker.com/engine/reference/run/#pid-settings---pid) 命名空间连接，配合放宽的 [security configuration（安全配置）](https://docs.docker.com/engine/reference/run/#security-configuration) 与 seccomp 限制，以支持原生调试与外部连通。适用于：

- **Hybrid development（混合开发）**
  - 连接容器外部的 ROS 节点
  - 适用于调试或可视化分布式系统
  - 对 DDS 发现与共享内存传输必不可少
- **Device connectivity（设备连接）**
  - 将主机硬件转发到容器
  - 适用于使用传感器与执行器的 ROS package
  - 对部分 GPU 驱动与 USB 设备必不可少

> **注意**  
> `devcontainer.json` 中的 `runArgs` 可按需启用或定制，扩大或缩小其作用范围，以更好匹配你的开发环境。默认配置仅将这些参数注释掉，以避免意外副作用或容器间串扰；取消注释后可覆盖更广泛的开发场景。

> **参见**  
> 关于在 Docker 容器中使用 DDS、调试器或设备的更多说明：
>
> - [How to Communicate Across Docker Containers Using the Host Driver](https://community.rti.com/kb/how-use-rti-connext-dds-communicate-across-docker-containers-using-host-driver)
>   - 使用 `host` 网络驱动，从 Docker 容器访问主机全部网络接口
> - [Communicate between two Docker containers using DDS and shared memory](https://community.rti.com/kb/communicate-between-two-docker-containers-using-rti-connext-dds-and-shared-memory)
>   - 通过进程间通信（IPC）使容器之间及容器与主机之间互通
> - [Debugging programs running inside Docker containers, in production](https://nvartolomei.com/debugging-programs-running-inside-docker-containers--in-production/)
>   - 在容器内调试程序时使用 strace、perf、gdb 等工具

## 使用 Dev Container

Dev Container 创建并完成初始化后，VS Code 会从项目根目录打开新工作空间；该目录挂载在 overlay colcon 工作空间的 source 目录中。此后你可像平常一样 build、test 和 debug，并额外获得已预配置的项目依赖、IntelliSense、linter 及其他扩展。打开新终端（Ctrl+Shift+`），`cd` 到 colcon 工作空间根目录，运行常用的 colcon 命令即可。

> **提示**  
> 你可以复用 `devcontainer.json` 中相同的脚本，进一步自动化本地开发工作流。

### 终端

若你更习惯使用 VS Code 内置终端以外的终端模拟器，可通过 Dev Container CLI 或 Docker CLI 的 `exec` 子命令打开独立 shell 会话：

- [Dev Container CLI](https://code.visualstudio.com/docs/devcontainers/devcontainer-cli)
  - `devcontainer exec --workspace-folder $NAV2_WS/src/navigation2 bash`
- [docker exec](https://docs.docker.com/engine/reference/commandline/exec/)
  - `docker exec -it <container-id> bash`

> **注意**  
> 直接通过 `docker exec` 启动的 shell 会话不会设置与 `devcontainer exec` 通过 `userEnvProbe` 相同的环境。额外环境变量包括 `REMOTE_CONTAINERS_IPC`、`REMOTE_CONTAINERS_SOCKETS` 等，供 VS Code、ssh 与 X11 使用。

> **留心**  
> 可手动 source `userEnvProbe` 提供的环境。例如，对默认的 `loginInteractiveShell` 探测：

``` bash
find /tmp -type f -path "*/devcontainers-*/env-loginInteractiveShell.json" -exec \
  jq -r 'to_entries | .[] | "\(.key)=\(.value | @sh)"' {} \; > .env
source .env
```

### 生命周期

使用 Dev Container 时，请留意容器本身的生命周期：容器是临时的，开发环境重建或更新时通常会被销毁并重新创建。因此最佳实践是：不要在容器内保存持久数据，而应使用项目 source 目录或单独挂载的 volume。若在容器内修改开发环境，请尽量将变更写入 Dockerfile 或 `devcontainer.json`，以便复现并与他人共享。

> **重要**  
> 当主机本身也是临时环境时（例如使用 Codespaces 等云端环境），这一点尤为关键——请务必 commit 并 push 本地变更到远程仓库：
>
> - [The codespace lifecycle（Codespace 生命周期）](https://docs.github.com/en/codespaces/about-codespaces/understanding-the-codespace-lifecycle)
>   - 在整个 codespace 生命周期内保持数据不丢失

### 重建

有时你需要重建 Dev Container——例如基础镜像或 `.devcontainer/` 配置已更新，或仅希望获得全新的开发环境。打开命令面板（Ctrl+Shift+P），选择 `Remote-Containers: Rebuild Container` 即可。

> **警告**  
> 重建容器会销毁对容器本身所做的变更（例如额外安装的 package 或环境修改）。但项目 source 目录及已挂载的 volume 不受影响。

例如，在以下情况下可能需要重建 Dev Container：

- 从容器 registry 拉取较新镜像
  - 尤其是 Dockerfile 中 `FROM` 引用的镜像标签
  - 或 `devcontainer.json` 中 `cacheFrom` 下列出的标签
  - 可定期手动执行，确保本地环境与 CI 一致
- 更新 Dev Container 配置
  - 尤其是修改 `Dockerfile` 中的依赖阶段
  - 或修改 `./devcontainer` 下的文件与命令
  - 构建缓存的复用程度取决于所做变更的严重程度

必要时，也可从零重建容器（即不使用 Docker 缓存）：选择 `Remote-Containers: Rebuild Container Without Cache`。该命令会在 `docker buildx` 中省略 `--cache-from`，并添加 `--no-cache` 与 `--pull`，避免复用已有镜像层，仅使用 registry 中的最新镜像。

> **警告**  
> 无缓存重建可能会从容器 registry 拉取较新镜像或安装较新 package（在 ROS 2 Rolling 开发中较常见）。此时你可能需要清理 overlay volume，以避免 ABI 不兼容或陈旧产物。

以下情况可能需要无缓存重建：

- 需要更新基础镜像
  - 尤其是 Dev Container 配置本身未改动时
  - 用于强制重新执行 Dockerfile 中的 `RUN` 指令
  - 例如未变更的 `apt upgrade` 或 `rosdep update` 命令

就本项目而言，重建过程不会影响 volume——即用于挂载 ccache 目录与 colcon 工作空间的那些。volume 管理由用户自行决定；其他项目可能有不同做法，请查看 `./devcontainer` 配置以了解各类容器资源如何管理。

> **提示**  
> 可通过 Docker CLI 或 VS Code Docker 扩展管理 Docker volume：
>
> - [Docker Volume CLI](https://docs.docker.com/engine/reference/commandline/volume)
>   - 使用子命令 create、inspect、list、remove 或 prune 管理 volume
> - [VS Code Docker extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)
>   - 便于创建、管理与调试容器化应用
