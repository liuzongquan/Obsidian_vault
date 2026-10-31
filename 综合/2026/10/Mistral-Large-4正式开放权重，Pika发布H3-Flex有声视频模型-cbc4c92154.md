---
title: "Mistral Large 4正式开放权重，Pika发布H3 Flex有声视频模型"
source: "机器之心SOTA模型"
category: "综合"
score: 82
published: "2026-10-30T18:40:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503989&idx=1&sn=80574de8a646b128aaedb680526f0cb1"
tags: ["Mistral Large 4", "Pika H3 Flex", "开放权重"]
---

# Mistral Large 4正式开放权重，Pika发布H3 Flex有声视频模型

Mistral开放万亿参数Mistral Large 4权重，Pika发布基于MiniMax H3的H3 Flex有声视频模型。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503989&idx=1&sn=80574de8a646b128aaedb680526f0cb1)

## 内容

原创 每日发现最新 2026-10-30 18:40 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2de1488a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFYJLT1thvOmOuPxQXO7LNd8fH4uYdqiar7Edm6daiajTkPqWFQ4pbGQW5S6JCKz97GialvyzM8XnTxXPxedmQ68Z7HvkfJcBJ7tPI%2F0%3Fwx_fmt%3Djpeg)

本期关注 Mistral Large 4、Pika H3 Flex、BabelArena、MiniCPM-OCR 1.0、ElevenLabs SFX v3 与 GitHub Replica。

> 10 月 30 日，今天值得关注的项目覆盖编程与安全、多模态视频、多语 Agent 评测、文档解析、音效生成和交互原型。Mistral Large 4 在 API 发布后开放权重，Pika H3 Flex 提供有声视频适配器与推理代码，MiniCPM-OCR 1.0 将文档解析与结果复核组合起来。

**💻 编程与代码安全**

**★ Mistral Large 4**

接收文本与图像，在百万 token 上下文中处理编程、Agent 和网络安全任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=051b22ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZtRvOIibU4hAjMHLW3xMj40UKKJAExC0n2D4Dibh3BRonMhYmpIia4xPXSYEdsq2UAZTnicPgcgIlKoBkSPumt7nZ5nqhIuANQfJ4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Mistral 于 10 月 29 日**开放 Mistral Large 4 权重**，其 API 已于月初发布。模型采用混合专家架构，总参数量为 1 万亿，每次激活约 490 亿参数，计入嵌入层和输出层后约为 520 亿。它支持 100 万 token 上下文，接收文本和图像，输出文本，面向编程、Agent 与网络安全等任务。

本次提供 FP8 与 NVFP4 权重，但万亿参数的整体规模仍对本地部署提出很高要求，NVFP4 路径面向 Blackwell 硬件。模型采用基于 MIT 修改的 Mistral Ecosystem Open-Weight License；将模型用于模型即服务业务，需要另行取得商业许可。开放权重不等于所有商业使用方式都无附加条件。

**上手门槛**

**开发接入**：🟢 低｜通过 Mistral API 调用

**自行部署**：🔴 极高｜万亿参数权重需多卡资源｜NVFP4 路径面向 Blackwell

模型权重：<https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B>

API 文档：<https://docs.mistral.ai/>

发布公告：<https://mistral.ai/news/mistral-large-4-oss/>

**🎬 有声视频生成**

**★ Pika H3 Flex**

结合最多 12 个图像、视频和音频参考输入，以六步推理生成有声视频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=090a4bdf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaR7Kl8UWMBiazbMUiabAfJLK1XrfPX72jHnwwQjOlJicnyvpkLfIaj9BOLLicBfufeibP8ZiclsMOd8JdjXVpXfCmbPicb7dia3vGOGNY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Pika 于 10 月 29 日发布 Pika H3 Flex，在 MiniMax H3 基础上进行后训练，将生成过程压缩到**六步推理**。模型可组合最多 12 个图像、视频和音频参考输入，原生输出支持 480p 与 768p，适合围绕已有素材约束画面与声音。

本次开放适配器和推理代码，权重受 MiniMax H3 社区许可约束，不能将其整体理解为 Apache 许可项目。4K 超分、五音轨分离和加速服务由 API 提供；创作网页计划于 11 月 2 日上线，尚不属于当前可用入口。官方验证的自行部署环境使用 H100 80GB，大请求可通过 CPU 卸载缓解显存压力。

**上手门槛**

**自行部署**：🔴 高｜官方验证环境为 H100 80GB｜大请求可使用 CPU 卸载

模型与适配器：<https://huggingface.co/Pika-Labs/Pika-H3-Flex>

发布说明：<https://creation.pika.art/blog/pika-h3-flex>

**🌐 多语 Agent 评测**

**★ BabelArena**

在 23 种语言的任务和工具环境中，评估 Agent 的任务完成能力与语言一致性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4da015d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbYpAwpaNRpicgExS4s9aoIlL6myiaVoKQmHyCeMLgNwtccPWjb4Y2osAdEyic2vKPC6hNXO43pbt6kibfaxpJp6erpXubgWrx2Hr4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Qwen 的 BabelArena 覆盖 **23 种语言**、13 个领域和四个基准家族。它将多语评测延伸到工具环境、模拟用户和评分文本，让 Agent 在相应语言的完整交互链路中执行任务，减少只翻译题目带来的评测偏差。

基准同时观察任务成功率、连续三次均成功的稳定性，以及执行过程中的语言一致性。项目报告显示，低资源语言场景更容易出现工具调用错误或切换到英语的现象，这些问题可能被单次任务的最终得分掩盖。

代码和数据已公开，统一运行器采用 Apache 2.0 许可，上游组件和数据各有许可边界；仓库同时标明，DeepPlanning 等部分内容的再分发许可尚未明确。运行评测需独立下载数据，并接入被测模型和辅助模型，部分任务还需工具沙箱。

**上手门槛**

**自行部署**：🟡 中｜需接入被测模型与辅助模型｜部分任务需要工具沙箱

评测仓库：<https://github.com/QwenLM/BabelArena>

数据集：<https://huggingface.co/datasets/Qwen/BabelArena>

**📄 文档解析与复核**

**★ OpenBMB MiniCPM-OCR 1.0**

以 1.3B 模型解析中英文复杂文档中的文字、表格、公式、印章及关键信息。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d2d5aa0e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFaXy6xW1I0TGGqib5ib6zoTxKbc1eR1ZtaeRYTHGloDHuYMRAoO1LJ36ZJdzfSpadHBZZyExJWGghibwJcQoEZ9XiazvsK8XAx3vVE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenBMB 于 10 月 28 日发布 MiniCPM-OCR 1.0。这个 **1.3B 参数**模型面向扫描件和拍照文档，可处理弯曲、倾斜等版面情况，提取中英文文字、表格、公式、印章与关键信息。项目同时提供 PPDocLayoutV3 布局模型与 SDK，将版面分析和内容识别组织为解析流程。

同批发布的 2B 参数 MiniCPM-OCR-Jev 用于检查已有 OCR 结果，对文字、公式和表格输出 0—1 分数，供后续复核参考。解析模型负责生成结果，评估模型为结果筛查提供另一条路径；分数仍需结合业务要求设定复核规则。

项目代码和权重采用 Apache 2.0 许可，并提供多种量化版本。开发者可以通过 SDK 组织解析管线，也可以调用云端 OCR 服务；自行部署时需考虑布局识别与内容识别组件的组合。

**上手门槛**

**开发接入**：🟢 较低｜提供 SDK 与云端 OCR 服务

**自行部署**：🟡 中｜需组合布局识别与内容解析管线｜提供多种量化版本

模型权重：<https://huggingface.co/openbmb/MiniCPM-OCR-1.0>

项目仓库：<https://github.com/OpenBMB/MiniCPM-OCR>

云 API 文档：<https://platform.modelbest.ai/console/docs/api/ocr>

**🔊 音效生成**

**★ ElevenLabs Sound Effects v3**

根据文字提示生成音效，改进同一提示中多个声音元素的呈现。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9188d04a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYcC5VgEsP60ialJNoONV1V6qbLGM2OtHbWKkPWBaHFaofP80ydmIPfMEQIz6oaD1EjzuMucNxzCib0xs5XqJyq3oicp6C2HMfehI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

ElevenLabs 于 10 月 29 日发布 Sound Effects v3。此次更新重点是更准确地响应包含多个音效元素的提示，同时改进音乐和人声内容的自然度，便于创作者在一个描述中组织更丰富的声音场景。

Sound Effects v3 已在 ElevenCreative 和 ElevenAPI 上线，采用托管服务，没有开放模型权重。官方文档将其列为**有限开放**，账号与地区会影响可用性，尚未获得权限的 API 请求可能返回 Unknown model；接入前需确认账户实际权限，使用按平台服务计费。

**上手门槛**

**在线使用**：🟡 中｜受账号权限及地区开放范围限制

**开发接入**：🟡 中｜受账号权限及地区开放范围限制｜按平台服务计费

在线体验：<https://elevenlabs.io/sound-effects>

API 文档：<https://elevenlabs.io/docs/overview/capabilities/sound-effects>

发布公告：<https://elevenlabs.io/blog/sound-effects-v3>

**🛠️ 交互原型制作**

**★ GitHub Replica**

结合现有组件、设计规范与文档，用自然语言构建和迭代交互原型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d253856a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZQ7LjJkcqQW5NUUgTTmlQDYice8fYd2HMriaDfAiaQwaBiaWkDG5t6LibCPfRcI2Ux4lFDXNpaQlIbD1j3AdjcoJY355SvzE0HwjKs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

GitHub 于 10 月 28 日以 **MIT 许可**开放 Replica。它将已有组件、设计规范和项目文档纳入原型制作过程，让使用者通过自然语言在 Copilot 应用中持续调整交互，便于在实现正式功能前验证界面与操作流程。

普通本地原型流程可以不部署服务器，但仍需 Copilot 套餐或自行提供模型服务；自备模型提供商功能处于公共预览阶段。团队需要集中分享和评论时，可选部署 Replica Hub，这会增加服务部署与维护工作，不是开始制作本地原型的必要步骤。

**上手门槛**

**自行部署**：🟢 较低｜可在本地制作原型｜需 Copilot 套餐或自备模型服务

项目仓库：<https://github.com/github/replica>

本地原型文档：<https://github.com/github/replica/blob/main/docs/local-prototyping.md>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1a854fa0&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247503989%26idx%3D1%26sn%3D80574de8a646b128aaedb680526f0cb1)
