---
title: "Canva发布Craft图像生成模型，上海AI实验室开源书生-A1.5科研智能体模型"
source: "机器之心SOTA模型"
category: "人工智能"
score: 82
published: "2026-10-23T18:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503935&idx=1&sn=594298b6b61dfcaf921240003d5b401c"
tags: ["书生-A1.5", "Canva Craft", "MiniMax M3.1"]
---

# Canva发布Craft图像生成模型，上海AI实验室开源书生-A1.5科研智能体模型

上海AI实验室开源35B MoE科研Agent书生-A1.5，Canva发布先构图后渲染的Craft图像模型，MiniMax M3.1 Flash开放权重。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503935&idx=1&sn=594298b6b61dfcaf921240003d5b401c)

## 内容

原创 每日发现最新 2026-10-23 18:30 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e0f6b2b9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFYUaD5ZALtBmIk8mibhrdp2BMTCaoPHcZPKwiaHriao5icSuh9IHaX87EEwEhzXEjlF5zx1dvANMMpDq05iakudrgx8EoJJSF8xQicB4%2F0%3Fwx_fmt%3Djpeg)

科研智能体书生-A1.5（Sage-A1.5），图像生成模型Canva Craft，应用运维Agent Replit Monitoring Agent，多模态编程模型MiniMax M3.1 Flash，有声视频生成模型FastH3-Omni。

> 10 月 23 日，今天值得关注的项目覆盖多模态编程、科研 Agent、图像与视频生成及应用运维：MiniMax M3.1 Flash 开放权重，Canva Craft 以先构图、后渲染的流程生成图像，Replit Monitoring Agent 把生产问题排查与修复接入应用运维。

**🔬 科研智能体**

**★ 书生-A1.5（Sage-A1.5）**

拆解探索任务并调度并行子智能体，支持科研搜索、代码和工具协作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=75484b45&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbLqsrNMbqicnlHgHV0IzZlicKujz59rdButpuYibAjThHMb2u59jibeKk7uVx6KibUafZpj374UIRFb8B7VLDkvFmibFBvFJBM2SKX0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

上海人工智能实验室的书生-A1.5 是一款 35B MoE 通专融合 Agent 模型，支持 262,144 上下文，权重采用 Apache 2.0 许可证。它可把复杂任务拆成多个部分，让子 Agent 在独立上下文中并行推进，适合科研搜索、代码工具使用和长程探索。

模型还提供可选的 Verification 机制，在自身推理过程中检查证据并修正策略，无需额外引入外部 critic 模型。独立上下文为子任务提供各自的工作空间，但子 Agent 仍需要宿主系统实际执行；下载权重后，还需接入工具与子智能体执行环境，才能组成完整工作流程。

**上手门槛**

**自行部署**：🟡 中｜35B 模型｜需接入工具与子智能体执行环境

模型权重：<https://huggingface.co/InternScience/Sage-A1.5>

项目介绍：<https://alpha-innovator.github.io/Sage-A1.5/>

**🎨 图像生成**

**★ Canva Craft**

先规划构图再渲染图像，支持 2K 输出与 55 种语言的图中文字。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f3dce02&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFa2J2viaJibT88RamALtv45PVUA3JNR7iaoqxdssmszibxsdNxW98nCXPkDrnibrC0IACZ3nGnerKBAAGWD2M5aibnticTibiboLHh2vgMo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Canva 于 10 月 22 日发布 Craft，将图像生成分为构图规划与像素渲染两个阶段。模型先安排画面，再完成视觉呈现，支持 2K 输出和 30 多种宽高比，可用于需要不同画幅的设计素材生成。

Craft 支持在图像中生成 55 种语言的文字，为同时包含文字与视觉内容的设计提供了生成入口。目前已可通过 Canva Dream Lab 使用，并提供公开 API，分别面向在线创作与开发接入。官方提到的 MCP 接入及 fast、ultrafast 版本仍属后续计划，当前可用范围应以已开放的入口为准。

**上手门槛**

**在线使用**：🟢 低｜通过 Canva Dream Lab 使用

官方介绍：<https://www.canva.com/newsroom/news/canva-craft/>

**🛠️ 应用运维**

**★ Replit Monitoring Agent**

从生产告警追查问题、修改并验证代码，把修复结果交回应用团队。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=79ce5188&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZP6EkS23V1cNpPu4v4gmsQmfsc4IQianj9YWVr4HAJtBpIppNkvWich0BGib9mhgA24f1BnolbWNOgMGibnqeZEQVzZiaRasicvCYs0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Replit 于 10 月 22 日发布 Monitoring Agent，将生产问题的处理流程接到已部署应用上。出现告警后，它可以自动调查原因、修改代码并验证修复，再汇报处理结果，让团队从发现问题继续推进到修复与部署。

这项能力主要适合已经在 Replit 部署应用的团队，把日常告警后的排查、修改和验证串成一条工作流程。自动发布可以选择开启，因此是否让修复直接进入生产环境，仍取决于团队的设置。使用时应区分修复验证与自动发布这两个环节，并按自身运维方式决定后续部署安排。

**上手门槛**

**在线使用**：🟢 低｜需已在 Replit 发布应用｜自动发布由用户选择开启

官方介绍：<https://replit.com/blog/replit-monitoring-agent>

**💻 多模态编程**

**★ MiniMax M3.1 Flash**

开放支持百万上下文的多模态模型权重，处理编程与工具调用任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3942e558&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZsxxFB2GrG3AlcYrEBk7Y1LB75QWT04zGibTQpnvh7cS7b5icEMsTkeQEWmdqiaiaCYnpjZzLMalMLGn5Va2Mib3EQhFZdWQ9LybTg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MiniMax M3.1 Flash 今天的新变化是开放权重，为自行部署多模态编程与工具调用能力提供了入口。模型总参数约 428B，每次激活约 23B，支持 1M 上下文，可在较长输入中处理信息并调用工具。

这次权重采用 NVFP4 与 MXFP8 混合量化，并内置 DSpark 推测解码头。部署仍面向高规格算力：NVIDIA 的官方示例使用 4 张 B200 或 GB300，支持 vLLM、SGLang。对希望接入自有基础设施的团队，这些示例提供了实施路径，但不能据此理解为消费级显卡可直接运行。

**上手门槛**

**自行部署**：🔴 极高｜官方示例使用 4 张 B200 或 GB300｜支持 vLLM / SGLang

模型权重：<https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash>

部署文档：<https://docs.nvidia.com/dynamo/dev/recipes/minimax-m3-1>

**🎬 有声视频生成**

**★ FastH3-Omni**

结合文本、图像、视频与声音参考，以八步蒸馏生成同步有声视频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb005ef6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZlFlpD4yCa58n5v55JjZibgs035z15pibjdkEibicSKAjibcYxo7QYuKAOjs5icMDzw4POliakpVonEicfnpN3n2CfpxWCGyVCic3E3zJE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

FastH3-Omni 是 NuvaLab 与 FastVideo 基于 MiniMax H3 推出的有声视频生成项目，10 月 20 日发布，本期作为近期更新补充。它可以结合文本及图像、视频、声音参考生成同步有声视频，单次最多支持 9 张图片和 3 段视频引用。

项目采用八步蒸馏，并开放模型权重与训练代码，为研究参考素材控制和有声视频生成提供了可继续开发的基础。官方还提供 RTX 5090 32GB 的本地方案，使用 NVFP4，默认输出 480p；运行时需要组合模型组件、卸载文本编码器并配置预计算表。该方案给出了具体消费级硬件路径，但不能直接推广到所有消费级显卡。

**上手门槛**

**自行部署**：🟡 中｜RTX 5090 32GB 方案默认 480p｜需组合模型组件与卸载配置

项目介绍：<https://haoailab.com/blogs/fastvideo-omniref-update/>

代码仓库：<https://github.com/hao-ai-lab/FastVideo>

模型权重：<https://huggingface.co/collections/FastVideo/fasth3-omni>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=25e67791&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247503935%26idx%3D1%26sn%3D594298b6b61dfcaf921240003d5b401c)
