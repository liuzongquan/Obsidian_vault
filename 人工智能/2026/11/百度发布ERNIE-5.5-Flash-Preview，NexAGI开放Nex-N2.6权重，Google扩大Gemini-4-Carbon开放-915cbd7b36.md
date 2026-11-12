---
title: "百度发布ERNIE 5.5 Flash Preview，NexAGI开放Nex-N2.6权重，Google扩大Gemini 4 Carbon开放范围"
source: "机器之心SOTA模型"
category: "人工智能"
score: 80
published: "2026-11-12T18:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504093&idx=1&sn=3c6a2402bb77052badddbcd91f62ad0c"
tags: ["ERNIE 5.5 Flash", "Nex-N2.6", "Gemini 4 Carbon"]
---

# 百度发布ERNIE 5.5 Flash Preview，NexAGI开放Nex-N2.6权重，Google扩大Gemini 4 Carbon开放范围

机器之心汇总百度ERNIE 5.5 Flash Preview开放千帆API、Nex-N2.6开放FP8权重等模型更新。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504093&idx=1&sn=3c6a2402bb77052badddbcd91f62ad0c)

## 内容

原创 每日发现最新 2026-11-12 18:30 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1089862d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFZvu3HboucBRoYloj2iag0fibibK8fCdMLEHNNtw8bb6yrAVhRdO9Fdb3yH2yxauiaN167RS6bunhvcDY3mVD4glYdtiaLJyWv3hmow%2F0%3Fwx_fmt%3Djpeg)

编程与工具调用模型ERNIE 5.5 Flash Preview，多模态电脑操作模型Nex-N2.6，多模态推理模型Gemini 4 Carbon，世界模型PAN2，本地工具调用模型QVAC BotPsy-0.8B，协作与数据分析功能Claude Whiteboards / Sheets / Data，机器人智能体框架uni-robot-agent。

> 11 月 12 日，今天值得关注的更新覆盖编程与工具调用、世界模型、本地智能体和协作办公：ERNIE 5.5 Flash Preview 开放千帆 API，Nex-N2.6 在 API 之后补上开放权重，PAN2 则用图像与文本动作生成未来场景视频。

**💻 编程与工具调用**

**★ ERNIE 5.5 Flash Preview**

处理编程、工具调用与知识工作，支持百万 token 纯文本上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8836043&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaTZuVe4H5XSvDH2WbbYKQZjopC6JIYgnEEyngvBrShOFZ15h5Jfl3bnQFqldOT8iat1ibKQnQlUkXZxQtaSrOOZADlQIYic0iam58%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

百度于 11 月 11 日发布首次后训练预览版，基于 Flash Base，采用 280B 总参数、14B 激活参数的架构，支持 1M 上下文。模型面向编程、工具调用与知识工作，适合需要读取长材料并连续执行任务的开发流程。

当前开放的是千帆 API，**权重计划于 11 月 25 日前开放**，尚不能下载部署。该版本输入输出为纯文本，演示中的 3D 或视频工作流需要外部工具配合，不能理解为模型直接生成这些媒体。

**上手门槛**

**开发接入**：🟢 低｜千帆 API 已开放

官方发布：<https://ernie.baidu.com/zh/release/ernie-5-5-flash-preview/>

千帆控制台：<https://console.bce.baidu.com/qianfan/modelcenter/model/buildIn/detail/am-abe18d298d70>

**★ Nex-N2.6**

运行多模态电脑操作、编程和长期工具任务，新增开放 FP8 权重。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=555f62c3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYp5Iej5M78SHyPGyErTniaH9LSnickibu3nibpcziaGsH1dnOicsEUtVNFCZ9vXa8EIex2bHMjf7t6mEXLpU5OsEia5B6eU1PIr7uIuo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

由上海创智学院发起的 NexAGI 推出 Nex-N2.6，基于 GLM-5.3-Flash 构建，规模为 321B。继 API 开放之后，本次新增可下载的 FP8 权重，并采用 Apache 2.0 许可证，让开发团队可以进一步评估自行部署。

模型面向电脑操作、编程和长期工具任务，重点减少重复推理及调用不存在工具等问题。**开放权重不等于轻量部署**：这一规模仍需要多卡服务器；希望先验证任务效果的团队可以通过 OpenRouter API 接入。

**上手门槛**

**开发接入**：🟢 低｜可通过 OpenRouter API 调用

**自行部署**：🔴 极高｜321B FP8 权重｜需多卡服务器

模型权重：<https://huggingface.co/nex-agi/Nex-N2.6>

API 接入：<https://openrouter.ai/nex-agi/nex-n2.6>

**★ Gemini 4 Carbon**

结合多模态输入与百万 token 上下文，处理复杂推理和长程编程。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=565014da&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZyglD2NAaZsichLnsM9VAoqp7uCEzFeo9XVz9kOkJgXVuyKrS3ZNDLwKs619aA4sImzYZ3NkptBaylSpAPHvPQXjiccaSbib7l9E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Google 于 11 月 10 日扩大 Gemini 4 Carbon 的开放范围，面向付费开发者提供 AI Studio API 接入，并覆盖企业用户及 Ultra 应用用户。模型重点处理复杂推理与长程编程，适合需要持续理解材料和推进任务的工作。

它支持文本、图像、音频与视频输入，输出为文本，上下文达到 1M token。多模态输入便于把不同形式的材料放入同一任务，但**本次开放不包含模型权重**，开发者仍需通过付费服务调用。

**上手门槛**

**开发接入**：🟢 低｜面向付费开发者开放 API

官方发布：<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/>

API 接入：<https://aistudio.google.com>

**🎬 世界模型**

**★ PAN2**

根据图像和文本动作生成最长 20 秒视频，用于模拟未来场景。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89fa6bef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFaSSkCxqXUgCm8KwsHhiaIMSybKWRibK839YDr9MITs0LibwR64FfkvRVQPN4TnWQVkKEfZhzsweB9BWvp0evPGlsMDdXibZDgwA7Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MBZUAI 的 IFM 团队于 11 月 11 日发布 PAN2 动作条件世界模型。它以图像和文本动作作为条件，生成最长 20 秒、704 × 1248 分辨率、24fps 的视频，用连续画面呈现动作之后可能出现的场景变化。

系统包含 29B 视频骨干与 9B 文本编码器，规划环节还需要外部大语言模型。代码和权重采用 Apache 2.0 许可证，适合研究动作驱动的视频模拟；**生成画面不构成真实物理保证**，部署也需要承担多个大型组件的资源成本。

**上手门槛**

**自行部署**：🔴 高｜多个大型模型组件｜需 GPU 资源及外部规划模型

模型权重：<https://huggingface.co/IFM/PAN2>

**🧪 本地工具调用**

**★ QVAC BotPsy-0.8B**

用 0.8B 小模型在本地执行函数调用与多步任务，提供 BF16 和 GGUF 权重。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=689dfe60&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYOVYGzd0UBribrm8qJp0d19m42cxbuZuwJWsxKNsmOp75UBianFYZ0SzByxoeMc9pzmoib4taamY6icxOVd5oIljsrJ7ZEq1aZXCE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Tether 于 11 月 11 日发布 QVAC BotPsy-0.8B，基于 Qwen3.5，面向本地函数调用与多步任务。模型以 Apache 2.0 许可证提供 BF16 和 GGUF 权重，给开发者在本地应用中加入工具选择能力提供了较轻的起点。

它优先面向英语和中低复杂度任务，更适合边界清晰的操作流程。**模型并非装好即可使用的手机助手**：开发者仍需接入工具、实现执行逻辑，再把模型输出转换为实际操作；小参数规模主要降低了本地运行的资源门槛。

**上手门槛**

**自行部署**：🟢 低｜0.8B 小模型可本地运行｜提供 GGUF 权重

模型权重：<https://huggingface.co/qvac/BotPsy-0.8B>

GGUF 权重：<https://huggingface.co/qvac/BotPsy-0.8B-GGUFs>

**📊 协作与数据分析**

**★ Claude Whiteboards / Sheets / Data**

在 Claude 中协作整理白板、编辑多标签表格，并开展数据分析。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=970f41af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZYC1ea6lw9Uicv4Ct4xYKz2ib0rVNYoufiaGBfgb4icMCxUS9dHHaJFiayv2b769v2S32h700RjRatBtMqqGAM5EwzJkMhV6hB0E7A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Claude 于 11 月 10 日更新 Whiteboards、Sheets 和 Data：前两项以测试版面向付费计划开放，Data 则进入正式版。白板支持协作整理内容，Sheets 支持公式、多标签工作表，以及导出 XLSX 和 CSV 文件。

Data 面向数据分析、数据仓库连接和分享等工作，其中部分能力仍处于测试阶段。**这些功能并非全部免费开放**，企业用户使用白板和表格还需要管理员开启。选用时应结合账户计划与团队设置确认可用范围。

**上手门槛**

**在线使用**：🟢 低｜需付费计划｜企业白板与表格需管理员开启

官方介绍：<https://claude.com/resources/articles/more-ways-to-work-with-claude-sheets-whiteboards-and-interactive-connectors>

**🤖 机器人控制**

**★ uni-robot-agent**

用统一工具接口连接机器人仿真与实机，支持直接调用和动作模型协同。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=10c1d5d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYLxD3XZPHGAkmpxicM6LdGsibIurVvicNqIjWTsrhM6DFvvCF1C4L4chpHe3zpM1eqF42OBCA0xoKTeEGLCbGlibiaAgY3tMR5cicqo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

uni-robot-agent 是 MIT 许可证开源的跨环境机器人智能体框架，使用 Codex 或 Claude Code 作为运行时，通过统一工具接口连接仿真和实机。最新 v0.2 增加 Clean 四工具模式，并扩展 Hybrid 模式的使用范围。

Direct 模式直接调用工具，Hybrid 则结合 Pi0.5 动作模型，支持 RoboDojo、LIBERO 等环境及监控回放。**目前可用的实机路径包括 ARX ONE**；仿真仍需 Linux、GPU 和视觉模型 API，完整部署更适合具备机器人开发条件的团队。

**上手门槛**

**自行部署**：🔴 高｜仿真需 Linux 与 GPU｜需视觉模型 API 及智能体运行时｜需完成仿真环境适配

项目地址：<https://github.com/Open-RUA/uni-robot-agent>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=600e1d01&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504093%26idx%3D1%26sn%3D3c6a2402bb77052badddbcd91f62ad0c)
