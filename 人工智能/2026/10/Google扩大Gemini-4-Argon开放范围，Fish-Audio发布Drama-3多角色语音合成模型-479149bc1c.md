---
title: "Google扩大Gemini 4 Argon开放范围，Fish Audio发布Drama 3多角色语音合成模型"
source: "机器之心SOTA模型"
category: "人工智能"
score: 82
published: "2026-10-14T18:31:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503856&idx=1&sn=b94284e1a3a988da5c9f2c2a3084bd89"
tags: ["Gemini 4 Argon", "Drama 3", "LFM2.5"]
---

# Google扩大Gemini 4 Argon开放范围，Fish Audio发布Drama 3多角色语音合成模型

机器之心汇总：Gemini 4 Argon扩大开放、Fish Audio发Drama 3多角色语音模型等。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503856&idx=1&sn=b94284e1a3a988da5c9f2c2a3084bd89)

## 内容

原创 每日发现最新 2026-10-14 18:31 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=21d0d36d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFZ7OEka7sVhX3aU4RkiayiaxJKQbic2mRo2Ez8ZnibJ0HQEX8L0uaJSnAqFwCkM94MXxmDOicIiauI82rnfhaYhMDDOiaRrpPic37ZkZXs%2F0%3Fwx_fmt%3Djpeg)

长资料分析模型Gemini 4 Argon，多角色语音合成模型Fish Audio Drama 3，轻量推理模型Liquid AI LFM2.5-24B-A2B，结构化决策模型Amos 1系列，机器人控制模型自然意志Natura-1。

> 10 月 14 日，今天值得关注的项目覆盖长资料分析、多角色语音、轻量推理、结构化决策与机器人控制：Gemini 4 Argon 扩大开放，Drama 3 支持用文字指挥多角色配音，Natura-1 则展示了从人类第一人称经验到灵巧手操作的训练路径。

**🧠 长资料分析**

**★ Gemini 4 Argon**

结合百万 token 上下文与工具调用，分析多模态长资料并处理多步任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=036abcbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYeTzKdIbFWQYZHD93RBrd9RhpYa15rj3BrgcSxN8jPWd1Qp6345f4AH3uezRricFW7iag2yC9mic5R0RzhsicwC4fJic93PFibdpWPE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Gemini 4 Argon 继 9 月 30 日限制预览后，于 10 月 13 日扩大开放。它可接收文本、图像、视频、音频和 PDF，输出文本，适合把不同形式的材料放在同一任务中分析。Gemini 应用的 Pro、Ultra 用户，以及付费 Gemini API、AI Studio 用户均可使用。

模型采用 **1,048,576 token 的统一输入输出上下文**。同步请求默认最多输出 65,536 token；更长输出需使用后台模式，且仍与输入共享上下文预算。函数调用、代码执行、结构化输出和结合搜索核验信息，为长资料整理与多步任务提供了配套能力。

**上手门槛**

**在线使用**：🟢 低｜Gemini 应用需 Pro 或 Ultra 订阅

**开发接入**：🟢 低｜提供付费 Gemini API

API 文档：<https://ai.google.dev/gemini-api/docs/models/gemini-4-argon>

发布说明：<https://blog.google/innovation-and-ai/products/gemini-app/gemini-4-argon-availability/>

**🎙️ 多角色语音**

**★ Fish Audio Drama 3**

用文字指挥情感、节奏与停顿，一次生成最多 16 位说话人的多角色语音。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d7311fed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZ0up9wOtso8YicQnqiaFZAmgdnZiaHqpiaHU4dqjGibibc2iaOQX6xdWwZOt2BzX1flJic3IicTuhkDLFwQKViaDOBUWLpabxfXyoDIGzlo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Fish Audio 于 10 月 13 日发布 Drama 3 预览版。这款语音合成模型采用 MoE 架构，总参数 35B、激活参数 3B，支持 83 种语言。用户可用文字描述情绪、节奏和停顿，也可通过局部标签控制片段，一遍生成多角色对话。

目前网页生成和 TTS API 已开放；**精细交互编辑仍限小范围邀请**，编辑 API 尚未普遍开放。权重采用 Fish Audio Community License v1.0，允许符合条件的商业使用，托管服务另需授权。自行部署也需要考虑资源：官方 FP8 方案至少需要 48GB 显存的 NVIDIA GPU。

**上手门槛**

**在线使用**：🟢 低｜网页可生成语音

**开发接入**：🟢 低｜提供 TTS API

**自行部署**：🔴 高｜官方 FP8 方案至少需要 48GB 显存的 NVIDIA GPU

在线体验：<https://beta.fish.audio/drama-3/>

模型权重：<https://huggingface.co/fishaudio/drama-3>

项目代码：<https://github.com/fishaudio/fish-speech>

**🧪 轻量推理**

**★ Liquid AI LFM2.5-24B-A2B**

以 2.45B 激活参数执行推理与工具调用，为 Agent 和本地工作流提供模型选择。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69e7a6b6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYMGY4uKQUBSG7dvWZHT8p38zvlgicjicTKJrGvrNZdVYlpurwgMrWia73g1YA93tibCnu64sov2E3Uf15HM0zrlruMcakMmOoQp1o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Liquid AI 于 10 月 13 日开放 LFM2.5-24B-A2B 权重。模型总参数 24.0B、激活参数 2.45B，面向 Agent、工具调用和本地工作流。上下文从上一代的 32,768 token 扩展至 131,072 token，可在一次任务中容纳更长的材料与交互记录。官方建议知识密集型任务搭配检索或网页搜索。

模型支持 GGUF、MLX、vLLM、SGLang 和 ONNX 等运行方式，并提供网页与云端 API。**激活参数少不等于只需加载 2.45B 权重**，本地资源仍需按 24B 总权重及量化规格估算。权重采用自定义 LFM Open License，商业使用需留意 1,000 万美元年营收许可门槛。

**上手门槛**

**在线使用**：🟢 低｜提供官方 Playground

**开发接入**：🟢 低｜提供云端 API

**自行部署**：🟢 较低｜提供 GGUF 量化与 Apple Silicon 的 MLX 4-bit 版本｜需容纳 24B 总权重及上下文缓存

发布说明：<https://www.liquid.ai/blog/lfm2-5-24b-a2b>

模型权重：<https://huggingface.co/LiquidAI/LFM2.5-24B-A2B>

在线体验：<https://playground.liquid.ai>

API 文档：<https://docs.liquid.ai>

**🔀 结构化决策**

**★ Amos 1 系列**

把文本、JSON 与图像转成选择、判断和评分结果，用于工单分流与 Agent 路由。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=544142db&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbJgv3mHFCG0apB1b1iaDbDogQzM22M6lxaKsgIabKKqHR3KChEwt5IVF7DDobw5s1Y3S7ziamuLXDvQNWwREicSpZ0Cp1Ziaz3VdY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Amos 1 系列面向结构化多模态决策，包含 large 27B、medium 9B、small 2B 和 mini 0.5B 四个规格。系列提供文本决策，以及图像判断与框选能力；支持文本、JSON 等输入，以及单选、多选、判断和评分等输出形式，并可返回概率。

模型通过一次前向计算给出结果，适合工单分流、内容筛选和 Agent 路由。各规格能力范围不同，选型应围绕具体决策任务评估。项目提供公开 API 和官网 Playground，Hugging Face 权重采用 Apache 2.0 许可证。公共接口无需密钥，但会保留请求用于改进模型。

**上手门槛**

**在线使用**：🟢 低｜官网提供 Playground

**开发接入**：🟢 低｜提供结构化决策 API

官方网站：<https://amos.scira.ai/>

API 文档：<https://amos.scira.ai/docs/>

模型权重：<https://huggingface.co/collections/mukaddamzaid/amos-1>

**🤖 机器人控制**

**★ 自然意志 Natura-1**

根据语言和视觉输入控制 20 自由度灵巧手，执行搬运、擦拭与工具使用等操作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f82fbb02&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbsZBiaiaHatLD06AD2Aia7ic2DK6rpxFSgCq1tsjWINp2lATqWczFugVbHu81qAhB6c3BHdzoBejiaoCnMzwx7H58M4qTOZYULDmJY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

自然意志于 10 月 13 日发布 Natura-1。这款 50B MoE 模型先用超过 100 万小时的第一人称人类经验预训练，再用机器人数据后训练。它根据语言、视觉输入驱动灵巧手，官方公布的观察—动作循环为 100 毫秒。

实机展示覆盖搬运、擦拭、工具使用、书法和折叠等操作，也包含多步空间指令与否定条件。展示中的六项长程任务另有微调，因此不能将全部表现理解为零样本能力。

目前公开的是技术说明和实机视频，**尚未公布模型权重、代码或公开 API**。

技术说明：<https://www.naturewill.com/blog/natura-1>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=2a384449&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247503856%26idx%3D1%26sn%3Db94284e1a3a988da5c9f2c2a3084bd89)
