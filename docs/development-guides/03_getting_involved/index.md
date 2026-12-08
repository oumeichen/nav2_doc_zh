# Getting Involved（参与贡献）

> 原文：[Getting Involved](https://docs.nav2.org/development_guides/involvement_docs/index.html)  
> 所属：[Development Guides](../index.md)

作为开源项目，我们欢迎并鼓励社区直接向 Nav2 提交补丁。在协作式开源环境中，提交变更的标准与方法有助于减少活跃开发社区可能带来的混乱。

本文说明如何参与项目讨论、记录并跟踪缺陷与增强请求，以及如何向项目提交补丁，使你的补丁能更快被代码库接受。

## Getting Involved（参与进来）

如果你有兴趣参与 Navigation 2，首先欢迎你！我们鼓励所有人参与——从学生、初级开发者、资深开发者到管理者。从缺陷修复、功能开发、新算法到重构，每个人都能找到可做之事。

所有 ROS 2 TSC Working Group 的会议都在 [working group calendar](https://calendar.google.com/calendar/embed?src=agf3kajirket8khktupm9go748%40group.calendar.google.com) 上。你可以在此找到 Navigation2 工作组会议的日期与时间（请确认本地时区）。通过该日历可将自己加入事件，使其出现在你的 Google 日历中，并获取 Google Hangouts 通话链接。我们鼓励所有感兴趣的人参加会议，介绍自己与项目，并了解大家在做什么。

此外，[ROS Discourse](https://discourse.ros.org/) 适合跟进社区中的大型讨论与公告。**这里不适合发问题或求助**。问答请前往 [ROS Answers](https://answers.ros.org/)。

最后，我们有 [Community Slack](https://join.slack.com/t/navigation2/shared_invite/zt-uj428p0x-jKx8U7OzK1IOWp5TnDS2rA)，可在公共频道实时交流，或通过私信与维护者讨论具体项目。若有兴趣为 Nav2 做贡献，这里是很好的加入之处。

若要贡献代码或报告缺陷，请参阅下方 **Process（流程）** 一节。

一段时间后，对某领域有兴趣并展现技术能力的开发者，我们会提升其为维护者（maintainer）。这将获得对受保护分支的推送权限、优先评审权，以及在 [About and Contact](https://docs.nav2.org/about/index.html#about) 上署名。目前成为维护者尚无清晰流程；但若你已持续参与并贡献数月，可能是合适人选，可向 [About and Contact](https://docs.nav2.org/about/index.html#about) 上列出的项目负责人发邮件。

## Process（流程）

在工作组会议上自我介绍之后（推荐但非必须），就可以开始了！我们推荐典型的开源项目流程，并重视细节与透明度。若你承诺了某事却需要撤回，请说明。我们都理解优先级会变化，提前告知能让任务回到公开任务队列。

流程很简单，如下：

1. 为任何你希望看到的问题或功能创建工单（ticket）。你不必亲自修复/实现所需补丁，但那样会很有帮助。报告缺陷本身也是有价值的贡献。
2. 若该工单或其他已有工单是你想做的，请在工单中评论声明认领。此时若能说明策略与时间线，将有助于周围协作者的规划。过程中请用关键节点更新进度，并回应维护者或其他用户的建设性反馈。
3. 任务完成后，提交 PR！请完整填写 PR 模板，确保我们充分理解你的工作。届时 1–2 名评审者会查看并给出反馈，以便合并进代码库。对琐碎改动，若维护者满意，可酌情在评审后直接合并；任何实质性改动应至少获得 1 名维护者与 1 名其他社区成员批准。

注意：我们认真对待代码质量，追求高质量且风格一致的代码。我们使用 ROS 2 提供的 lint 与静态分析工具（`ament_cpplint`、`ament_uncrustify`、`ament_cppcheck` 等）。所有 PR 都会在 CI 中用相应 ROS 发行版构建，并运行单元测试与系统级测试（含静态分析）。可在 pull request 中查看这些结果。功能开发期望补充覆盖该工作的测试。若因你的改动必须更新文档，也应包含在同一 PR 中。

## Licensing（许可）

许可对开源项目非常重要。它有助于确保软件继续在作者期望的条款下可用。

由于大量源码从其他 ROS 1 项目移植而来，每个包有各自的许可证。贡献应按该包的主导许可证进行。全新包应以 [Apache 2.0 license](https://www.apache.org/licenses/LICENSE-2.0) 提供。

许可证告诉你作为开发者从版权持有人处获得了哪些权利。贡献者充分理解并同意许可条款非常重要。有时版权持有人并非贡献者本人，例如贡献者代表公司工作时。

若因故 Apache 2.0 或 BSD 许可证不适合你的工作，请联系项目维护者讨论你的顾虑或需求。我们可能在合理范围内为特别出色的工作考虑特例（但不会接受任何使其不适合商业使用的许可证）。

## Developer Certification of Origin (DCO)

为善意确保满足许可标准，Nav2 鼓励遵循 Developer Certificate of Origin（DCO）流程。

DCO 是附加在开发者每次贡献上的声明。在贡献的提交信息中（本文稍后描述），开发者只需添加 `Signed-off-by` 声明，即表示同意 DCO。

实践中更简单的做法是：`git commit -s -m "commit message."`。其中 `-s` 会自动添加该声明。若某次提交忘记添加，可通过 `git commit --amend -s` 轻松补上。

开发者提交补丁时，即承诺其有权按许可证提交该补丁。DCO 协议如下，亦见 [http://developercertificate.org/](http://developercertificate.org/)。

```
Developer's Certificate of Origin 1.1

By making a contribution to this project, I certify that:

(a) The contribution was created in whole or in part by me and I
    have the right to submit it under the open source license
    indicated in the file; or

(b) The contribution is based upon previous work that, to the
    best of my knowledge, is covered under an appropriate open
    source license and I have the right under that license to
    submit that work with modifications, whether created in whole
    or in part by me, under the same open source license (unless
    I am permitted to submit under a different license), as
    Indicated in the file; or

(c) The contribution was provided directly to me by some other
    person who certified (a), (b) or (c) and I have not modified
    it.

(d) I understand and agree that this project and the contribution
    are public and that a record of the contribution (including
    all personal information I submit with it, including my
    sign-off) is maintained indefinitely and may be redistributed
    consistent with this project or the open source license(s)
    involved.
```

---

返回 [Development Guides](../index.md)
