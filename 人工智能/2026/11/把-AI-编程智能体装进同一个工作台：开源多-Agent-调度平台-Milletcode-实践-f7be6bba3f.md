---
title: "把 AI 编程智能体装进同一个工作台：开源多 Agent 调度平台 Milletcode 实践"
source: "InfoQ 中文"
category: "人工智能"
score: 78
published: "2026-11-25T15:45:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297979&idx=2&sn=68388033f47d87a3f7a2dfae3c39bc59"
tags: ["Milletcode", "多Agent调度", "自托管工作台"]
---

# 把 AI 编程智能体装进同一个工作台：开源多 Agent 调度平台 Milletcode 实践

开源多Agent调度平台Milletcode发布v0.11.0，可将Claude Code等编程智能体与本地远程项目统一接入Web工作台。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297979&idx=2&sn=68388033f47d87a3f7a2dfae3c39bc59)

## 内容

InfoQ 2026-11-25 15:45 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=20a532a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgoQ1E9YWBp4EGbyicz70u1lHRSUtqlUGrqFpBRja2zl8mMDvEIb9T0XQrtrzVap214Pa5ILxMUqrnOYiaYXwAcVjMbqOBtpibmeU%2F0%3Fwx_fmt%3Djpeg)

AI 编程工具正在从“代码补全助手”进化为能够阅读项目、修改文件、执行命令和运行测试的编程智能体。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 | 开源多 Agent 调度平台 Milletcode 实践

当 AI 编程工具从代码补全助手进化为能够阅读项目、修改文件、执行命令和运行测试的编程智能体，研发管理的重点也开始从“会不会写代码”转向“如何分派任务、观察过程、控制风险并验收结果”。Milletcode 希望用一个自托管的 Web 工作台，把这些环节连接起来。

AI 编程工具正在从“代码补全助手”进化为能够阅读项目、修改文件、执行命令和运行测试的编程智能体。

但当团队真正开始高频使用这些工具时，新的问题也随之出现：不同智能体散落在不同的终端里；本地项目与远程服务器需要分别管理；任务执行到一半，难以判断是在运行、等待审批，还是已经异常退出；代码修改、终端调试、文件查看和 Git 操作之间，也缺乏统一的工作入口。

换句话说，当 AI 开始承担更多研发任务之后，我们不仅需要更强大的 Agent，也需要一个管理 Agent 的工作台。

为此，我们开源了 Milletcode 多 Agent 调度平台。它是一个自托管的 Web 工作台，可以将 Claude Code、SmartCode 等 AI 编程智能体，以及本地和远程项目统一接入浏览器，完成项目发现、任务下达、实时输出、人工审批、文件管理和结果验收。当前版本为 v0.11.0。

* 官网：<https://milletcode.com>
* GitHub：<https://github.com/milletcode/milletcode>

为什么需要多 Agent 调度平台

过去，一个开发者通常只需要维护一套开发环境。引入 AI 编程智能体之后，研发工作的组织方式开始发生变化。我们可能会让 Claude Code 修复一个后端问题，让另一个智能体处理前端页面，同时在远程开发机上运行耗时任务。此时，Agent 已经不只是一个编辑器插件，而更像是一个个可以接收任务、操作项目并交付结果的执行单元。

随之而来的是几个管理问题：

* 项目如何统一接入？本地目录、远程服务器和不同组织的项目，不应该分别使用一套操作方式。
* 任务如何持续跟踪？一个长任务可能运行几十分钟，不能依赖开发者一直盯着终端。
* 执行过程如何保持可控？删除文件、修改配置、执行高风险命令，仍然需要人工审批。
* 执行结果如何验收？对话结束并不等于交付完成，还需要查看文件、检查 Git 变更、运行测试和调试服务。
* 不同智能体如何共存？团队可能同时使用不同 CLI、模型、账号和 API 网关，不希望被单一工具绑定。Milletcode 正是围绕这些问题设计的。

需要说明的是，Milletcode 所强调的“调度”，主要是对智能体、项目、会话和运行环境进行统一接入、任务分派与过程管理，而不是定义一个自动拆解任务、控制 Agent 间通信的协作工作流框架。它不准备取代现有编程 Agent，而是让这些 Agent 更容易被日常使用和管理。

Milletcode 的核心特性

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)1. 多组织、多项目、多智能体统一管理

Milletcode 以“发现路径”接入项目。配置一个本地或远程目录后，平台会扫描其直接子目录，将包含 README.md 或 .git 的目录识别为项目，并在控制台中以卡片形式展示。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=434d981b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhLLZnAbUwNj2QePLxd7vuA5QjzEibUmaxxuV7KgibPHmiccVvAmBvOWalHIPNv2gZkibTb8shiat0htHnHwl9yVpBFQHQRRzCCicgrAALDwVuUdno%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 1  Milletcode 项目控制台：集中查看和管理多个项目

项目之下可以创建多个智能体会话。每个会话使用便于理解的复合键：

```
org/project/agent-name/session-name
```

例如：

```
milletcode/order-service/claude-code/default
```

相比一串随机 UUID，这种标识更容易出现在 URL、REST API 和自动化脚本中。会话元数据和输出由嵌入式 redb 数据库持久化，后端重启后仍可查看和恢复。这种模型也让“一个项目并行处理多个任务”变得更自然：可以为不同任务建立独立会话，而不必在同一个终端上下文里反复切换。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)2. 接入不同智能体，并明确标注成熟度

Milletcode 通过适配器接入不同智能体。当前主要能力状态如下：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=37eb8f96&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhLLZnAbUwNgQSCHDePnQeJRjZ5QkWg87M6lzlrQh1ghwYJmzVqWsSNDdIQM0jIQzu6Hgb3Ribs5flGnkezyDFKEMy5icZN2iaib6FXticbfW5Lc8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

平台支持为智能体实例分别配置 CLI 路径、API Key、启动参数、发布渠道和审批策略。例如，同一套工作台可以面向不同运行环境使用不同配置，而不必让所有项目共享一份全局环境变量。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d2547d5c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FhLLZnAbUwNgfEMawbvepCS1FPDYcu8AUjODChGobbwud9pm3Fle2dfAvn9peMPQiaPjaefVib5EdsWjSuIsVg2Xloc7JDCa1KiaorRJ6z7mpSw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 2  智能体选择界面：在项目中按任务选择运行智能体

此前规划中的 codewhale、opencode 接入目前已暂缓，后续将根据真实用户反馈和使用场景重新评估优先级。相比快速增加适配器数量，我们更希望优先保证已接入能力的可用性和一致性。对于仍在开发或测试中的能力，我们也会明确标注状态，而不是笼统地写成“全面支持”。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)3. 通过 SSH 管理远程项目

很多研发任务并不发生在开发者本机，而是在远程开发机、测试服务器或专用构建节点上。Milletcode 可以将任意 SSH 可达主机的目录配置为项目发现路径。创建会话后，智能体直接在远程主机上读写文件、执行命令，浏览器只是统一的操作窗口。

它主要具有三个特点：

* 复用 ~/.ssh/config 中的主机别名、端口、私钥和跳板机配置；
* 通过 SSH 连接池跨会话复用连接；
* 使用 SFTP 管理远程项目文件，本地与远程项目采用一致的操作方式。

这意味着团队不必为了接入 Agent 再设计一套远程执行协议。只要目标主机支持 SSH，并安装了相应的智能体 CLI，就可以纳入工作台。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)4. 实时输出与人工审批并存

自动化程度越高，越需要清晰的控制边界。Milletcode 使用 WebSocket 推送智能体输出、审批请求和状态变化。会话状态包括启动中、运行中、等待审批、已停止、已完成和异常等，开发者不必通过进程状态猜测任务是否仍在运行。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea7bfd92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhLLZnAbUwNiaCEqb5tjiaMgVGeLIRu1Rtc0tEaTkHwibV6ZfxBqSTnXZDP2C45jGMo68BhHo2nlB0xmr6tHOLRVmbLPTicSwLGmhwQemic9DnkB8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 3  会话窗口：流式查看智能体输出，并在同一会话中继续交互

当智能体发起需要授权的操作时，平台会展示审批提示，使用者可以选择批准或拒绝，并附加评论。对于 kubectl delete、rm -rf 等受保护命令，还可以通过配置强制进入审批流程。平台也提供 auto\_approve 选项，但我们建议只在完全信任、隔离良好的环境中开启。日常使用时，保留人工审批仍然是更稳妥的默认选择。

此外，闲置会话可以推送 Lark 通知，减少长任务完成后无人跟进、或者智能体等待输入却无人发现的情况。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)5. 从任务下达到结果验收，尽量留在同一个工作台

一个编程任务真正完成，通常还包括许多“对话之外”的动作。为此，Milletcode 将以下能力集成到了同一个 Web 工作台：

* 浏览、读取和下载项目文件；
* 通过 SFTP 管理远程文件；
* 执行常用 Git 操作；
* 打开浏览器终端；
* 转发远程服务端口；
* 通过隧道访问远程服务；
* 安装和分发官方或第三方技能包。

其中，终端直连与端口转发目前属于 Alpha 功能，技能模块仍处在持续完善阶段。它们适合在受信任的环境中使用，不应被理解为已经可以无条件暴露到公网的通用远程访问方案。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)6. 自托管、可集成，数据留在自己的环境中

Milletcode 采用自托管模式，项目文件、会话数据、审批记录和运行环境都由部署者自行管理。后端提供 REST API 和 WebSocket 接口。除了通过浏览器操作，也可以将项目查询、消息发送、审批处理和会话恢复接入已有的研发平台或自动化流程。

项目使用 AGPL-3.0-only 许可证。可以自由使用、学习、修改和再分发代码；如果将修改后的版本作为网络服务提供，需要按照许可证要求向服务用户提供相应源代码。具体条款以仓库 LICENSE 文件为准。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)7. 双线 GPT API：主备配置快速切换

在实际研发场景中，GPT API 的稳定性会直接影响相关智能体功能的连续性。Milletcode 支持双线 GPT API 配置，可以在工作台中分别维护主线路与备用线路的 API 配置，并结合模型选择使用。日常请求使用主配置；当主站出现故障、网络异常或服务不可用时，使用者可以切换至已经准备好的备用配置，快速恢复 GPT API 访问。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7193d6e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhLLZnAbUwNjT17PIn7mziaFpfVRk0JlfMg3EPvs3xOM9R513jWbsjvEiaHGzD4dSexVcecaQTDPlWLVMSFo8womImg3RLybf5XTpjJ8gDfkro%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这项能力的价值在于缩短故障时的人工恢复路径：无需临时修改整套运行环境，只需在主备配置之间进行切换，即可继续发起请求。主备配置均可提前维护，切换动作由使用者主动完成，便于根据实际故障情况控制恢复时机。

对于依赖 GPT API 的会话与相关功能，双线配置可以降低单一服务入口异常带来的影响。建议主备线路使用相互独立的服务入口与凭据，并提前验证备用配置的可用性，避免主备线路同时受到同一故障影响。

技术架构：Rust 后端与浏览器工作台

Milletcode 的整体架构相对直接：

```
┌────────────────────────────────────┐  
│ Svelte 5 + TypeScript 前端         │  
│ 项目、会话、审批、文件与终端界面   │  
└──────────────┬─────────────────────┘  
               │ REST API + WebSocket  
┌──────────────▼─────────────────────┐  
│ Rust + Axum 后端                   │  
│ Agent Adapters                     │  
│ Session Manager + EventBus         │  
│ Project Manager                    │  
│ Terminal / PortForward / Tunnel    │  
│ Auth / Skills / Notifications      │  
└──────────────┬─────────────────────┘  
               │  
       ┌───────┴────────┐  
       │                │  
    本地项目        SSH 远程项目  
       │                │  
    本地 Agent      远程 Agent CLI  
       │                │  
       └───────┬────────┘  
               │  
          redb 持久化
```

后端使用 Rust、Axum、Tokio 和 redb，前端使用 Svelte 5、TypeScript、Vite 与 Tailwind CSS。生产构建时，前端产物会嵌入后端二进制，因此部署时不必分别维护两套运行时服务。

与 Paseo、Multica 相比，  
Milletcode 的差异在哪里

在多 Agent 管理领域，Paseo 和 Multica 都是值得关注的产品。Paseo 更偏向跨设备的智能体开发环境，提供桌面、移动端、Web 和 CLI 客户端，并在并行 Agent、Git worktree、插件体系及智能体适配广度方面具有较完整的能力。Multica 则更像一个人与 AI 智能体共同工作的任务管理平台，围绕 Issue、任务分派、执行记录、技能复用、团队协作和自动化触发构建工作流。

Milletcode 选择了另一个侧重点：以浏览器为统一工作台，以 SSH 为远程执行通道，尽量复用目标环境已有的基础设施，而不是在每台目标机器上再部署一套平台控制组件。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)核心差异不是“是否支持 SSH”，而是“SSH 的另一端是什么”

需要特别说明的是，Paseo 同样支持通过 SSH 连接远程环境。因此，三者之间的差异不能简单概括为“Milletcode 使用 SSH，而其他产品不使用”。真正的区别在于远程架构：

MilletCode：控制端直接通过 SSH 在目标主机上执行命令、启动智能体 CLI，并通过 SFTP 管理文件。目标端不需要运行 Milletcode 专用 daemon。

Paseo：SSH 主要作为客户端到 Paseo daemon 的传输通道。按照其官方连接文档，远程主机需要事先启动 Paseo daemon，SSH 连接本身不会安装、启动或配置该 daemon。

Multica：工作机器需要运行 Multica agent daemon。daemon 负责检测智能体 CLI、注册运行时、接收任务、启动执行并回传结果。可以将三者的远程链路简化为：

```
MilletCode：  
浏览器 → Milletcode 控制端 → SSH → 目标主机上的智能体 CLI  
Paseo：  
客户端 → SSH / TCP / Relay → 远程 Paseo daemon → 智能体 CLI  
Multica：  
Multica Server → WebSocket → 工作机器上的 Multica daemon → 智能体 CLI
```

对比概览

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ccedb8a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhLLZnAbUwNg0jNxibfictlibENuEiczhSME5fTibV3ytEKJdY5tyfFrC3x78JbibIoY4QR7y8ByghqIy0ib7SeI7mAQGHibZkmPtnBRUFMiby1nZr3FI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)无专用远端 daemon，带来什么实际价值

“少安装一个组件”并不自动等于“绝对更安全”，但在企业内网和高合规环境中，它确实能带来一些容易落地的工程收益。

第一，减少目标端的软件部署和运维范围

目标机器不需要额外运行 Milletcode 控制面进程，也不需要为此增加一套升级、监控和常驻进程管理制度。对于已经拥有统一 SSH 运维体系的服务器，接入成本更低。

第二，减少额外的平台控制面和监听端口

Milletcode 的远程命令执行和文件传输都通过 SSH 通道完成，不需要为了平台控制在目标端另外开放一个 Milletcode 服务端口。这有助于减少新增网络入口和潜在攻击面。

这并不意味着其他方案必须向公网开放端口。例如，Paseo 也可以让 daemon 只监听回环地址，再通过 SSH 转发访问。真正的差异仍然是：目标端是否需要额外运行平台自己的控制组件。

第三，复用企业已有的访问控制体系

很多企业已经围绕 SSH 建立了账号授权、密钥轮换、主机指纹、堡垒机、跳板机和访问审计制度。Milletcode 可以直接复用这些既有能力，而不要求团队为智能体平台重新设计一套远程接入路径。

对于只允许通过堡垒机访问的内网服务器，这种方式尤其合适：智能体仍然运行在目标内网主机上，代码和执行环境不需要迁移到外部 SaaS，Milletcode 控制端只需具备符合企业规范的 SSH 接入权限。

> 说明：SSH 只是传输与访问控制基础，并不会自动让整个系统“合规”。实际安全性仍取决于账号权限、密钥管理、主机指纹校验、审批策略以及智能体 CLI 本身的权限配置。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)现阶段的适配策略

从智能体适配数量、客户端覆盖和协作功能来看，Milletcode 与 Paseo、Multica 各有不同的产品取舍。现阶段的策略是优先围绕真实用户场景，把 Claude Code、SmartCode 和 Codex 等适配做深，同时完善远程环境、审批和交付体验。

对于更多智能体的接入，团队会持续跟进，并根据用户反馈和实际客户样本决定优先级，而不是为了扩充功能列表，上线尚未得到充分验证的适配器。如果你更关注自托管、轻量部署、复用既有 SSH 与堡垒机体系，以及减少目标端平台组件，Milletcode 会是更贴合这一类场景的选择。

快速开始：二进制安装

目前我们针对 Linux 和 macOS 集成了自动安装脚本： 只需要执行：

```
curl -sfL https://milletcode.com/install.sh | sh
```

> 注意：该方式需要确保从 github.com 下载二进制网络顺畅。

快速开始：从源码运行 Milletcode

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)1. 准备环境

需要准备以下环境：

* Rust 1.75 或更高版本；
* Node.js 18 或更高版本，以及 npm；
* Git 和基础编译工具；
* 已安装并完成登录的 Claude Code CLI；
* 如果接入远程项目，还需要可用的 SSH 密钥登录环境。

Claude Code CLI 可以这样安装：

```
npm install -g @anthropic-ai/claude-code  
claude
```

按照提示完成登录即可。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)2. 获取代码并初始化

```
git clone https://github.com/milletcode/milletcode.git  
cd milletcode  
make init
```

make init 会一次性完成依赖检查、配置初始化、构建安装和系统服务注册。其中，配置初始化会生成 ~/.milletcode/config.toml，创建随机登录账号、密码和初始工作目录。

在 Linux 上，平台使用 systemd 管理服务；在 macOS 上，则使用 LaunchAgent。首次启动后，可以编辑配置文件，再执行：

```
make service-restart
```

本机使用时，浏览器访问：

```
http://127.0.0.1:3030
```

服务器部署时，将地址替换为服务器 IP 或域名即可。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)3. 配置项目目录和智能体

配置文件位于 ~/.milletcode/config.toml。一个简化配置如下：

```
[auth]  
mode = "plain"  
[auth.plain]  
user = "admin"  
password = "请替换为强密码"  
[project.discovery_paths.default]  
path = "~/Codes"  
[agent]  
default_agent = "claude"  
approval_timeout_secs = 600  
[agent.instances.claude]  
name = "Claude Code"  
enabled = true  
auto_approve = false
```

其中，~/Codes 是项目根目录。假设目录结构为：

```
~/Codes/  
├── order-service/  
│   ├── .git/  
│   └── README.md  
└── web-console/  
    ├── .git/  
    └── README.md
```

平台扫描后，会将 order-service 和 web-console 识别为两个项目。修改配置并重启服务后，登录工作台，点击“扫描项目”，即可看到对应项目卡片。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)4. 创建第一个智能体会话

进入项目详情页后，选择 Claude Code，保留默认会话名或者输入一个便于识别的任务名，再输入初始任务并创建会话。例如：

> 请先阅读项目 README 和测试配置，了解项目结构。
>
> 然后运行现有测试，定位失败原因。
>
> 修改代码前先说明你的修复方案；修改完成后重新运行测试，
>
> 最后汇总变更文件和验证结果。

执行过程中，可以直接查看流式输出和工具调用。如果出现审批提示，可以批准、拒绝或补充要求。会话停止后，也可以基于已有历史恢复，而不必重新建立上下文。

接入远程开发环境：  
通过堡垒机访问内网主机

假设目标项目位于一台无法从办公网直接访问的内网服务器上，必须通过企业堡垒机连接。目标拓扑如下：

```
Milletcode 控制端  
        │  
        │ SSH  
        ▼  
   企业堡垒机  
        │  
        │ SSH direct-tcpip 通道  
        ▼  
   内网开发服务器  
        │  
        └── 启动 Claude Code 等智能体 CLI
```

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)1. 配置堡垒机和目标主机

在运行 Milletcode 的机器上编辑 ~/.ssh/config：

```
Host corp-bastion  
    HostName bastion.example.com  
    User ops  
    Port 22  
    IdentityFile ~/.ssh/id_ed25519_bastion  
    StrictHostKeyChecking yes  
    ServerAliveInterval 30  
    ServerAliveCountMax 3  
Host intranet-dev  
    HostName 10.20.8.15  
    User dev  
    Port 22  
    IdentityFile ~/.ssh/id_ed25519_dev  
    ProxyJump corp-bastion  
    StrictHostKeyChecking yes  
    ServerAliveInterval 30  
    ServerAliveCountMax 3
```

其中，corp-bastion 是堡垒机别名；intranet-dev 是内网目标主机别名；ProxyJump corp-bastion 表示通过堡垒机连接目标主机；IdentityFile 分别指定两段连接使用的私钥；StrictHostKeyChecking yes 表示启用严格的主机密钥校验。

建议先手动验证：

```
ssh corp-bastion  
ssh intranet-dev
```

首次连接时应核对主机指纹，并将可信主机写入 known\_hosts。在高合规环境中，不建议为了方便而设置 StrictHostKeyChecking no。

Milletcode 的 SSH 实现支持读取 HostName、User、Port、IdentityFile、ProxyJump、StrictHostKeyChecking、UserKnownHostsFile 和保活参数；代码中也包含基于 ProxyJump 的多跳连接处理。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)2. 准备目标主机

目标主机需要具备可访问的 SSH 服务、已授权的目标端账号、项目目录及相应文件权限，以及已安装并完成登录的智能体 CLI。以 Claude Code 为例：

```
npm install -g @anthropic-ai/claude-code  
claude  
which claude
```

记录 which claude 输出的绝对路径，例如 /home/dev/.local/bin/claude。这里不需要在目标主机安装 Milletcode 服务端或专用 daemon，但智能体 CLI 仍然是实际执行任务的必要组件。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)3. 将内网目录加入 MilletCode

编辑控制端的 ~/.milletcode/config.toml：

```
[project.discovery_paths.intranet]  
path = "~/projects"  
hostname = "intranet-dev"  
remote_mode = "ssh"  
[project.discovery_paths.intranet.paths]  
claude = "/home/dev/.local/bin/claude"
```

保存后重启：

```
make service-restart
```

随后在工作台重新扫描项目，即可看到内网主机上的项目。创建会话后，智能体直接在 intranet-dev 对应的服务器上运行，文件查看和下载则通过 SFTP 完成。整个过程中，SSH 私钥保留在运行 Milletcode 的控制端，不会下发到浏览器。

通过 API 接入现有研发流程

如果希望将 Milletcode 接入内部平台，可以在 [auth.plain] 中配置以 sk- 开头的静态 API Token，然后通过 Bearer Token 调用接口。

查询项目：

```
curl \  
  -H "Authorization: Bearer $MILLETCODE_TOKEN" \  
  http://127.0.0.1:3030/api/projects
```

向一个已有会话追加任务：

```
curl -X POST \  
  -H "Authorization: Bearer $MILLETCODE_TOKEN" \  
  -H "Content-Type: application/json" \  
  -d '{"content":"运行测试并总结失败原因"}' \  
  http://127.0.0.1:3030/api/sessions/default/order-service/claude-code/default/message
```

除此之外，平台还提供会话停止、恢复、审批、历史记录、文件访问、技能管理和终端等接口。对于已经拥有研发门户或 CI 系统的团队，可以把 Milletcode 作为智能体执行与会话管理层，而不是强制使用者更换原有工作入口。

部署与安全建议

Milletcode 管理的不只是聊天记录，还包括真实项目、终端和远程主机，因此部署时需要明确安全边界。建议至少做到以下几点：

* 不要将 3030 端口直接暴露到公网。可以只绑定 127.0.0.1，再通过 Nginx 或 Caddy 配置 TLS 反向代理，也可以使用防火墙限制来源 IP。
* 默认保留人工审批。不要因为追求自动化而随意开启 auto\_approve。
* 只接入自己拥有且信任的主机。远程目录意味着智能体可以在目标主机上执行命令。
* 谨慎使用 Alpha 功能。终端直连相当于把目标环境的 Shell 暴露给工作台使用者；端口转发则会扩大远程服务的可访问范围。
* 妥善保管 API Key、登录密码和 SSH 私钥。推荐结合最小权限账号、网络隔离和访问控制使用。

写在最后

AI 编程智能体正在改变代码的生产方式，但研发效率并不只取决于模型生成了多少代码，还取决于任务是否可分派、过程是否可观察、操作是否可控制、结果是否可验收。

Milletcode 希望解决的是这一层问题：把分散在终端、本地目录和远程服务器里的编程智能体，装进一个统一、自托管、可扩展的浏览器工作台。对于已经拥有 SSH、堡垒机和内网访问制度的团队，这种方式可以尽量减少对目标环境的侵入，让智能体调度融入既有研发基础设施。

目前项目已经正式开源，仍有部分适配器和功能处在 Alpha、Beta 或开发阶段。我们欢迎开发者下载体验，也欢迎通过 Issue、Pull Request 和使用反馈参与共建。

* 官网：<https://milletcode.com>
* 开源仓库：<https://github.com/milletcode/milletcode>
* 问题反馈：<https://github.com/milletcode/milletcode/issues>

**参考资料**

* [Milletcode 开源仓库] (<https://github.com/milletcode/milletcode)>
* [Milletcode 使用手册](<https://github.com/milletcode/milletcode/blob/main/docs/user-manual/zh-CN/README.md>
* [Milletcode SSH 远程运行实现](https://mp.weixin.qq.com/<https:/github.com/milletcode/milletcode/blob/main/backend/src/runtime/ssh.rs)>

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8ec8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgVzkJM1CouQLWF2bribyAZ2oBTTquZOicJrO0MoLZiaT90blaZG9me1hxkD1Tryagc3BicH0jlW5KnwmAV2gOfZNjJ4EzmIbTCuQQ%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D30)作者简介

风爻（王文沛），杭州玄米科技 CTO。杭州玄米科技有限公司是国内“AI 软件工厂”与智能运维（MSP）服务提供商，致力于用 AI 重构软件工业的交付体系，于 2025 年获得国家高新企业认证。公司以自主研发的软件工程智能体为核心引擎，依托自主知识产权的智能体协作与自动化交付平台，融合大模型、DevOps 与云原生技术，构建“需求—开发—测试—交付—运维”全链路闭环，可为客户提供从软件开发到智能运维的一体化服务。

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[黄仁勋杀回英伟达，董事会全票同意！老黄：迫不及待投入工作](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297803&idx=1&sn=b07d30198af3bc60c5c1720c36bb2484&scene=21#wechat_redirect)

[Pi创始人曝现代开发奇观：系统崩了，一屋子工程师都在问Claude怎么修](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297679&idx=1&sn=dd1f73bda6afad335919a3d693192da8&scene=21#wechat_redirect)

[“Windows该淘汰了！”Rails之父DHH开炮：微软上万工程师干不过一个人带着AI干活](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297737&idx=1&sn=6b4fe8700644cbc82a9919c2fbad7631&scene=21#wechat_redirect)

[姚顺雨团队深夜回应一切：下一代混元将大幅扩参，RSI 仍处早期，最难解决的是“想太多”](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297672&idx=1&sn=ae9e6b857a99459fb72743b7247e1099&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecae54c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=79e176be&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651297979%26idx%3D2%26sn%3D68388033f47d87a3f7a2dfae3c39bc59)
