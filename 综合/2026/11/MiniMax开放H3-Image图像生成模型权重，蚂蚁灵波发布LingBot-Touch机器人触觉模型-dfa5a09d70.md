---
title: "MiniMax开放H3-Image图像生成模型权重，蚂蚁灵波发布LingBot-Touch机器人触觉模型"
source: "机器之心SOTA模型"
category: "综合"
score: 82
published: "2026-11-11T18:09:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504082&idx=1&sn=ab59dea234f25ad325ca745bbd7e5e02"
tags: ["MiniMax-H3-Image", "LingBot-Touch", "权重开放"]
---

# MiniMax开放H3-Image图像生成模型权重，蚂蚁灵波发布LingBot-Touch机器人触觉模型

MiniMax开放H3-Image图像生成编辑权重，蚂蚁灵波发布机器人触觉表征模型LingBot-Touch。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504082&idx=1&sn=ab59dea234f25ad325ca745bbd7e5e02)

## 内容

原创 每日发现最新 2026-11-11 18:09 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d7ecc0af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFbX09araXkbAl6LvZ08YNErGg3YUjDx06BDSEApc60Icu2skRfmys6ug6iblmWhfIoFlSxibvWyfCm8lUaeKFb4iakHpYqqKM1ib2k%2F0%3Fwx_fmt%3Djpeg)

图像生成与编辑模型MiniMax-H3-Image，机器人触觉表征模型LingBot-Touch，语音识别模型ElevenLabs Scribe v3 / v3 Live，编程与工具调用模型Nex AGI Nex-N2.6。

> 11 月 11 日，今天值得关注的项目覆盖机器人触觉、图像生成、语音识别与 Agent：LingBot-Touch 开放触觉表征模型，MiniMax-H3-Image 开放高分辨率生图与编辑权重，Scribe v3 系列更新录音和实时转写能力。

**🎨 图像生成与编辑**

**★ MiniMax-H3-Image**

用 6 步采样生成约 1600 万像素图片，支持最多 16 张参考图参与编辑。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f9535955&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZJdTE8wmumnpZicfpAggFvUl7BhAdjej0xemj6ZttMTVe5A5cTSh6coticMW2pnOLBucgcjLrzEhVrArZ1jgPQicz9WD3xl6h51E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MiniMax-H3-Image 正式开放权重，将文生图和多参考图编辑统一到同一模型。它支持最多 **16 张参考图**，可组合人物、物品和场景素材；以 6 步采样直接生成约 1600 万像素的图片，例如 4096×4096，无需后置放大器。

模型同时提供在线产品和 API，开发者也可下载权重自行部署。权重采用自定义社区许可证，适用地域不含欧盟、英国、韩国和美国；年化收入超过 100 万美元，或向第三方提供托管服务时，须事先取得单独书面授权。

**上手门槛**

**在线使用**：🟢 低｜通过海螺网页使用

**开发接入**：🟢 低｜提供图像生成与编辑 API

在线体验：<https://hailuoai.com>

开发平台：<https://platform.minimax.cn>

模型权重：<https://huggingface.co/MiniMaxAI/MiniMax-H3-Image>

许可证：<https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/blob/main/LICENSE>

**🤖 机器人触觉**

**★ LingBot-Touch**

将不同传感器的触觉信号转成统一表征，为机器人精细操作提供感知信息。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a8a2692&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbICjlFMneC4bt5Irh2e58vPsCcrJTJ7JNGwncMderqCK2ZB5NHsFgry868ysPPfNQVx1H92UbWib9Q798p9eTyOl3vlDBUR66c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

蚂蚁灵波发布 LingBot-Touch，统一处理磁触觉、压阻式和视触觉信号。模型通过共享 Transformer 学习时空触觉表征，让不同硬件采集的触觉经验可以迁移到下游任务，减少操作模型对单一传感器的依赖。

官方已提供推理代码、样例及 Tiny、Small 权重入口，代码采用 **Apache-2.0 许可证**。开发者可先在 CPU 上运行样例提取特征；接入真实机器人时，仍需适配传感器数据并连接下游控制模型，它本身并非完整的机器人控制系统。

**上手门槛**

**自行部署**：🟡 中｜支持 CPU 样例推理｜需匹配传感器数据接口与下游模型

模型权重：<https://huggingface.co/robbyant/lingbot-touch-tiny>

Small 权重：<https://huggingface.co/robbyant/lingbot-touch-small>

代码与使用说明：<https://github.com/Robbyant/lingbot-touch>

**🎙️ 语音识别**

**★ ElevenLabs Scribe v3 / v3 Live**

分别处理录音转写和实时语音识别，改善多语言音频与多人对话的转写准确性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4cfb9737&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFY3hvP3kGF5dpNR2ZicC3V49vNepEYVAYzD7x0WKTelTeHU2NTTKMS5LEpxDOnTZFctTvoibzTcxxbw8RGjicbqvMKcZBVVA1jjCY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

ElevenLabs 发布 Scribe v3 与 v3 Live，前者面向录音文件，后者面向实时音频。官方报告，在覆盖 102 种语言的测试中，Scribe v3 相比 v2 的词错误减少 27%，同时改善多人录音中的说话人标注，适合会议记录、字幕和客服通话整理。

Scribe v3 可通过网页和 API 使用，v3 Live 通过实时 API 接入，适合需要边说边转写的应用。两者提供的是**语音转文字能力**，并非语音生成模型；当前按托管服务提供，未开放模型权重。

**上手门槛**

**在线使用**：🟢 低｜Scribe v3 支持网页转写

**开发接入**：🟢 低｜录音与实时音频使用不同接口

使用说明：<https://elevenlabs.io/docs/help-center/product/core-capabilities/speech-to-text/what-is-speech-to-text>

发布说明：<https://elevenlabs.io/blog/scribe-v3>

**💻 编程与工具调用**

**★ Nex AGI Nex-N2.6**

处理计算机操作、代码和长程工具任务，减少重复推理并适配当前可用工具。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d56b3418&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFargVbnckHWHkt4R3APsDja8ptoiahwg2IePs3zjHMlhpkDCwYeibsHNhIuNhwbCI9wrmiceq40xbfw4NzuL1O2rGS2dWiarM4Rxwk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Nex AGI 的 Nex-N2.6 已上线 OpenRouter，基于 GLM-5.3-Flash 构建，面向计算机操作、编程及需要连续调用工具的任务。平台说明，相较 Nex-N2.5-Pro，新版本重点减少重复推理，并更贴近当前环境提供的工具开展工作。

模型提供约 262K 上下文，适合保留较长的任务记录和代码材料。开发者可以通过 OpenRouter API 接入已有 Agent，评估其在多步骤任务中的执行表现，并按调用量付费。

**上手门槛**

**开发接入**：🟢 低｜通过 OpenRouter API 按量付费使用

模型与调用入口：<https://openrouter.ai/nex-agi/nex-n2.6>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9e1894e5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504082%26idx%3D1%26sn%3Dab59dea234f25ad325ca745bbd7e5e02)
