---
title: "美团上线LongCat-2.5正式版，商汤开源SenseNova-Loop-9B-Preview循环架构模型"
source: "机器之心SOTA模型"
category: "综合"
score: 82
published: "2026-11-02T18:51:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504010&idx=1&sn=5033d958ca9d77a8e3cae163911d9868"
tags: ["LongCat-2.5", "SenseNova-Loop", "循环架构"]
---

# 美团上线LongCat-2.5正式版，商汤开源SenseNova-Loop-9B-Preview循环架构模型

美团LongCat-2.5正式版上线，商汤开源SenseNova-Loop-9B，24层共享权重循环两遍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504010&idx=1&sn=5033d958ca9d77a8e3cae163911d9868)

## 内容

每日发现最新 2026-11-02 18:51 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=94c0ba2a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUibyxhuYSuFZmO9zeTibTuVLFb1ZwOBTMyxlggZtPgniaYY62ET0JVUicpX8PRyibpVrpTXAlBWEDkJQEiauLLicBlRcGqBfBiaUWbPHvxXq2hibeB5M%2F0%3Fwx_fmt%3Djpeg)

LongCat-2.5、SenseNova-Loop、Vela 3.0、MOSS-Live与DeepSeek编程Agent原型，附Mistral Large 4开放权重回顾。

> 11 月 2 日，今天关注的项目覆盖多模态编程、请求路由、实时语音与团队协作：LongCat-2.5 正式版上线，商汤开放循环架构模型 SenseNova-Loop，MOSS-Live 将全双工对话与后台任务执行结合。

**👁️ 多模态理解与编程**

**★ LongCat-2.5**

结合原生视觉理解与 Agent 编程，处理视觉设计、3D 创作及复杂代码库任务。

![LongCat-2.5](https://wechat2rss.bestblogs.dev/img-proxy/?k=ad22b7b6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbic11kwjpzma0AC3Vhc7byqFv1SY33TJ6iaxFuNn0ibaXqhziblFJZ3PyrVsNIceVDw9Awp0ow6YSzkNfVlTBIaFekhTlD3iaJXD5o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

美团 LongCat-2.5 **正式版于 11 月 2 日上线**。在此前 Preview 版本的基础上，正式版继续将原生视觉理解与 Agent 编程结合，面向需要同时理解画面和执行代码操作的任务。

它可以围绕视觉编程、创意设计和 3D 场景展开任务，也面向复杂代码库中的完整项目开发，通过多步工具调用推进工作。对开发者而言，重点是把图像中的需求与后续代码操作放进同一条任务链，减少在理解画面与执行修改之间反复转述。

官方提供与 Claude Code、Codex、Hermes 等工具的兼容接入路径。开发者可通过官方 API 将模型接入已有工作流，按需求测试视觉编程、代码库修改与多步工具调用。

**上手门槛**

**开发接入**：🟢 低｜通过官方 API 接入｜支持兼容编程工具

官方网站：<https://longcat.chat>

API 文档：<https://longcat.chat/platform/docs/zh/api-docs>

更新日志：<https://longcat.chat/platform/docs/zh/ChangeLog.html>

**★ SenseNova-Loop-9B-Preview**

用共享权重的循环计算增加模型深度，支持图文理解、文档处理、代码与工具任务。

![SenseNova-Loop-9B-Preview](https://wechat2rss.bestblogs.dev/img-proxy/?k=85471d14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbPSw9lhxjD4F4Xt5Q6iaX29u41zJS1BJDHgEzNOJCXuGq7zRA0oD90R2bEK2oB9QZ0elicQRjzK3ZEPJiae2ic92j1HAdO55KNsbU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

SenseNova 于 10 月 30 日开放这款预览模型的权重，采用 **Apache 2.0 许可证**。模型接收文字和图像，输出文字，可用于文档理解、代码及工具相关任务。

它的特别之处在于循环架构：32 层中有 24 层共享权重并执行两遍，总计进行 56 次层计算。这让模型增加计算深度，而不用为重复的层再复制一套参数。

自部署需要推理实现适配循环架构。模型卡提供自定义 Transformers 的单 GPU 示例；vLLM、SGLang 需采用指定开发分支，选择部署框架时应先核对支持情况。

**上手门槛**

**自行部署**：🟡 中｜已开放模型权重｜自定义循环架构需匹配推理实现

模型权重：<https://huggingface.co/sensenova/SenseNova-Loop-9B-Preview>

**🧭 路由与信息抽取**

**★ Vela 3.0**

为请求提供分类、路由和信息抽取结果，帮助系统选择后续处理路径。

![Vela 3.0](https://wechat2rss.bestblogs.dev/img-proxy/?k=d061eb33&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaxLnXOnRTNJl0bsZOiaFzydcwZXNzfpU2jMuthv0ibWe032H1sleIhVJcVniamHT8UHmC7SbtvmvFRIFiajIhQMCx8DMwuRgjK3rE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

vLLM Semantic Router 与 KRLabs 推出六款 Vela 3.0 模型，覆盖约 0.3B 至 27B 的不同规格。它们服务于决策与抽取，不是面向用户生成长篇回答的聊天模型。

fast 面向英文，支持 32K 输入，可返回分类概率、文本片段偏移、证据、实体与个人敏感信息识别结果。其骨干约 380M，但**完整模型含适配器约 1.65B、文件约 6.6GB**，不能将完整部署体量理解为 0.4B。

fast-vision 是图像决策与定位预览模型；lite 面向多语言和小型 GPU；mini 提供平衡选项，flash 与 turbo 则提供更大规格。系列采用 Apache 2.0 许可证，支持官方加载和本地 HTTP 服务，可按路由精度、语言及资源预算选择。

**上手门槛**

**自行部署**：🟢 较低｜fast 可在 CPU 上运行｜更大规格资源成本上升

模型合集：<https://huggingface.co/collections/vllm-sr/vela-30>

fast 模型：<https://huggingface.co/vllm-sr/vela3-fast>

**🎙️ 实时语音交互**

**★ MOSS-Live 1.0**

接收实时语音与视频，边听边说，并将复杂长任务交给后台继续处理。

![MOSS-Live 1.0](https://wechat2rss.bestblogs.dev/img-proxy/?k=22da7033&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFawXtNdBxHSpsY56utI7UAd7QlG2sbz85SNLVmr2bdxlPWGC6wx6jBmDfU6pReabXmFReOS0jXIrdaG2hfx3QP0la75ONbGHs4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MOSS-Live 1.0 目前处于 **Beta 阶段**，支持全双工实时交互，以语音和视频为输入，输出语音与文字。用户可以自然打断，它也能在持续对话中处理新的输入。

复杂推理或耗时任务可以异步委派到后台，前台继续交流。这种设计适合需要一边沟通、一边执行工作的语音助手，避免每次长任务都让对话停下来。官方还列出主动回应、多方场景中忽略非对己讲话、工具使用及同声传译等能力。

开发者可通过 WebSocket 的 /v1/realtime 接口，使用 moss-live-1.0 模型接入。应用需要持续传送音视频、接收语音与文字结果，并处理打断和播放进度等交互事件。

**上手门槛**

**开发接入**：🟢 较低｜提供实时 WebSocket API｜需对接音视频流

模型介绍：<https://platform.moss.cn/en/docs/models/moss-live/>

API 文档：<https://platform.moss.cn/en/docs/reference/moss-live/>

**💻 编程 Agent 协作**

**★ DeepSeek dsh-superagent-prototype**

围绕一个 GitHub 仓库组织任务、独立 Agent 会话与人工介入，探索持续协作方式。

![DeepSeek dsh-superagent-prototype](https://wechat2rss.bestblogs.dev/img-proxy/?k=70ca9e29&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFab2Bu0ugMOROzVFV2DzEEUpU26cW6ewRStBg4L0akKVSSuf1d5zdFVeQL2Hyk5P6Jp9wAcmpBAM5PyldBoRtlvK8t8xicZPZGE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

DeepSeek 开放 dsh-superagent-prototype，采用 MIT 许可证。这是基于 DeepSeekHarness 的**研究原型**，不能视为正式产品或已经生产就绪的服务。

其设计围绕一个 GitHub 仓库展开：监听 GitHub 事件，也可连接飞书；授权请求形成工作项，再进入独立 Agent 会话与工作目录，处理结果及 PR 回到原会话。Web 面板用于呈现工作状态和需要人工介入的环节。

值得关注的是它如何把请求、执行空间与协作反馈连接起来。不过，仓库描述的研究设计不代表全部能力已完整实现。试用者需要配置仓库授权、事件接入及模型服务，适合探索团队编程工作流，不宜直接当作无人值守交付系统。

**上手门槛**

**开发接入**：🟡 中｜需配置仓库授权与事件接入｜需连接模型服务｜研究原型

安装文档：<https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/SETUP.md>

项目地址：<https://github.com/deepseek-ai/dsh-superagent-prototype>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=be66c74d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504010%26idx%3D1%26sn%3D5033d958ca9d77a8e3cae163911d9868)
