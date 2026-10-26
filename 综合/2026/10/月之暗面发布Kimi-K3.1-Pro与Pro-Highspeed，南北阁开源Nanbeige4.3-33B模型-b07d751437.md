---
title: "月之暗面发布Kimi K3.1 Pro与Pro Highspeed，南北阁开源Nanbeige4.3-33B模型"
source: "机器之心SOTA模型"
category: "综合"
score: 85
published: "2026-10-26T18:33:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503944&idx=1&sn=722f50dee47a7b89b3a2c5fe80b9c5c1"
tags: ["Kimi K3.1 Pro", "Nanbeige4.3-33B", "1M上下文"]
---

# 月之暗面发布Kimi K3.1 Pro与Pro Highspeed，南北阁开源Nanbeige4.3-33B模型

月之暗面发布Kimi K3.1 Pro与Pro Highspeed，支持1M上下文，Pro Highspeed速度为Pro的2—3倍；南北阁开源33B稠密模型Nanbeige4.3-33B，上下文512K。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503944&idx=1&sn=722f50dee47a7b89b3a2c5fe80b9c5c1)

## 内容

原创 每日发现最新 2026-10-26 18:33 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8957971&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUibyxhuYSuFa75V3Sibia351rMJ48RtZK7ZmTMAltLA49G3riaAwPa4gGtK0x0HjiarR20EZQHUJ7uZBzpXu5GiaKPdvAxyEjSjDEcvtC4icrib5lb0%2F0%3Fwx_fmt%3Djpeg)

通用模型Kimi K3.1 Pro / Pro Highspeed，编程与办公模型Nanbeige4.3-33B，多模态决策模型d3-turbo，个人助手A5，GPU计算优化模块gpu-unlock-ada。

> 10 月 26 日，近期精选覆盖语言模型、决策模型、个人助手与算力工具：Kimi K3.1 Pro 提供 1M 上下文，d3-turbo 可在一次读取输入后回答多个判断问题。

**🧠 通用模型与编程**

**★ Kimi K3.1 Pro / Pro Highspeed**

处理长上下文中的代码、3D 创作和金融研究任务，提供 1M 上下文与高速版本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2514634c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZ3pek44M6dW3y3G5wbY1yrBlbjibUPRccx6cPjic7d30sQ2ROrCbbcPG26BTZur3uRNCmT7W6ktf1xtYewNiaOpkL6A2icg9sJml0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Kimi 于 10 月 24 日发布 K3.1 Pro 与 Pro Highspeed，采用 3T 级模型，支持 1M 上下文。模型面向代码、3D 创作、金融研究及 Agent 任务，可在长上下文中处理任务材料，并衔接工具使用与多步执行。

Pro Highspeed 提供更快的服务路径，官方称速度为 Pro 的 2—3 倍。目前 Kimi 网页、App、Kimi Code 和 API 均已上线。计划于 11 月 4 日前开放完整权重，**当前尚未开放**；需要本地运行的开发者仍需等待。

**上手门槛**

**在线使用**：🟢 低｜Kimi 网页与 App 已上线

**开发接入**：🟢 低｜提供标准 API 接口

发布说明：<https://www.kimi.com/en/blog/kimi-k3-1-pro>

在线体验：<https://www.kimi.com/>

API 平台：<https://platform.kimi.com/>

**★ Nanbeige4.3-33B**

以 33B 稠密模型处理复杂编程、职业办公和工具调用，支持 512K 上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=06b1f76d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbwTM81Ru7UZkicSeTsFRzpbocFBHibdf4jXDSAooRWqXljulYBqJWfcQVVYojF2uaghQVuNbptmYx8iazFiapnMiaiaibrVg5hxzf0A0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Nanbeige4.3-33B 是一款 33B 稠密模型，支持 **512K 上下文**，面向复杂编程、职业办公与工具调用。模型提供思考开关，可选择在多轮工具调用中保留前序推理内容，便于延续前序推理过程。团队报告其 Terminal-Bench 2.1 得分为 80.9。

权重按 Apache 2.0 许可证开放，可通过 Transformers、vLLM 或 SGLang 运行。它也承担系列教师模型的角色，供未来 3B 模型蒸馏使用，但该 3B 模型尚未发布。部署时需为 33B 原始权重和长上下文分别预留显存。

**上手门槛**

**自行部署**：🔴 高｜需承载 33B 原始权重｜长上下文增加显存需求

模型权重与说明：<https://huggingface.co/Nanbeige/Nanbeige4.3-33B>

**🎯 多模态决策**

**★ d3-turbo**

一次读取文本或视觉输入，回答多个选择、评分与定位问题，并返回概率。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5201129&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZIrAC2DsYHiaUWWSqfA9mbV1KicDCiaN5iax54xgPsTaP4jfKuJWpDkvhnlSxbzibrW2qXzquWoC6Yic1LHHS8lMBbxiaYk9eyaXTKnU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

vLLM Semantic Router 的 d3-turbo 已于 10 月 19 日提供服务。这款 27B 级模型实际参数量为 26.09B，接受文本、JSON、图像和视频输入，输出多选、是否、评分、定位与跟踪等判断的概率，不生成文本回答。

它可**一次读取输入后回答多个问题**，适合请求路由、内容筛选及视频目标判断。免费 API 每次最多支持 64 个问题，本地运行最多支持 255 个。模型默认上下文为 32K，可启用 131,072 token 长上下文；权重按 Apache 2.0 开放，上述参数量已包含视觉编码器。

**上手门槛**

**开发接入**：🟢 低｜无需账号，一键获取 API Key｜标准 REST 接口，免费 API 每次最多支持 64 个问题

**自行部署**：🔴 高｜需承载 27B 级原始权重，包含视觉编码器

模型权重：<https://huggingface.co/vllm-sr/d3-turbo>

服务入口：<https://decision.vllm-sr.ai/>

API 文档：<https://decision.vllm-sr.ai/docs>

**🤖 个人助手与记忆**

**★ A5**

保留跨会话记忆、跟踪工作空间变化，并提出由用户决定是否执行的后续建议。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=511511f3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZeyQ4SbWJIYlHTfeBNRR3GHtJicsRFf491GLWNxef3L1TeKsicNDcsEjC65MIjgZ2EoNxqekyhPZsgfLib27oUgzrzmrDMePLw9o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

A5 于 10 月 23 日推出技术预览，面向需要长期上下文的个人助手场景。它跟踪工作空间变化，主动提出后续建议，由用户决定执行。记忆以 Markdown 保存并由 Git 管理版本，空闲时整理过时或重复内容，也提供带来源的 Wiki。

当前仅发布 Harness 与安装包，源代码计划开放但**尚未开源**。支持 Intel 和 Apple 芯片 Mac，以及尚未充分测试的 Linux x86\_64 AppImage；需自行接入兼容模型服务，并支持 MCP 与 Skills。

**上手门槛**

**自行部署**：🟢 较低｜提供安装包｜需接入支持流式工具调用的 OpenAI 或 Anthropic 兼容模型服务

技术预览与安装说明：<https://huggingface.co/blog/KYLN24/introducing-a5>

**⚡ GPU 计算优化**

**★ gpu-unlock-ada**

通过 Linux 内核模块调整特定 Ada 显卡的计算配置，提升部分矩阵计算吞吐。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=01f60ebe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZibLTthicoyQCbspGhXbG9BI7ECcBsas28FDhpSSMkTbXoib9n1FgkTwfbvZHISHUPUV2a6iaicxdibldvXrdickKV3cAebviaKA1icGNA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

gpu-unlock-ada 是按 GPL 2.0 开放的实验性 Linux 内核模块，在 NVIDIA 驱动前启用 SM 速度选择覆盖。支持 RTX 4090，实验支持 RTX 4070 Ti SUPER；固件本地生成，需适配启动和驱动。

项目报告，FP16、BF16 且采用 FP32 累加的指令吞吐约翻倍；cuBLAS 的 FP16 实测提升约 12%—34%，随矩阵形状变化，某量化 MoE 则无增益。它不增加显存，也**不代表大模型普遍提速一倍**。

**上手门槛**

**自行部署**：🔴 高｜限指定显卡及 Linux 环境｜需处理内核模块、启动流程与驱动适配

源码与实验说明：<https://github.com/JustAResearcher/gpu-unlock-ada>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f9d9bcea&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247503944%26idx%3D1%26sn%3D722f50dee47a7b89b3a2c5fe80b9c5c1)
