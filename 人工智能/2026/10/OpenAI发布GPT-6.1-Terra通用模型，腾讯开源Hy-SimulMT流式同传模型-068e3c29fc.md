---
title: "OpenAI发布GPT-6.1 Terra通用模型，腾讯开源Hy-SimulMT流式同传模型"
source: "机器之心SOTA模型"
category: "人工智能"
score: 86
published: "2026-10-27T18:32:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503953&idx=1&sn=932a148077a9b56fe39dbe5d2c1ebecb"
tags: ["GPT-6.1 Terra", "Hy-SimulMT", "流式同传"]
---

# OpenAI发布GPT-6.1 Terra通用模型，腾讯开源Hy-SimulMT流式同传模型

机器之心汇总：OpenAI发布105万token上下文GPT-6.1 Terra，腾讯开源30B流式同传Hy-SimulMT。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503953&idx=1&sn=932a148077a9b56fe39dbe5d2c1ebecb)

## 内容

原创 每日发现最新 2026-10-27 18:32 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd94cc4d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFbib082Eg5ILiaxaMbicQnajGfa2THHjGFMSgkjAiaf2hwZ9Kdv6YCjlgAzzvHZq4rlDicvq5Yp1afrx2lEbsocxke62zgc6CNG8DsU%2F0%3Fwx_fmt%3Djpeg)

通用智能模型GPT-6.1 Terra，流式同传模型腾讯Hy-SimulMT，机器人控制模型InternW0，本地对话模型NVIDIA Nemotron 3.5 Bolt E4B，矢量设计模型Ideogram Vector 1.0。

> 10 月 27 日，本期关注的近期更新覆盖通用模型、流式同传、机器人控制、端侧对话和矢量设计：GPT-6.1 Terra 加强视觉推理与电脑操作，腾讯 Hy-SimulMT 开放边听边译的同传模型，Ideogram Vector 1.0 将生成结果直接交付为可编辑 SVG。

**🧠 通用智能**

**★ GPT-6.1 Terra**

处理长文本与图像，把视觉推理、电脑操作和自然写作接入日常工作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef57663f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZ9LQ1bfSahictjibGQxRZEcgJhSFTubUS1DBAEICnIy7YhIDL89X3mmgBJRFWmel0T1Y1Y1ULeFWXeKIpRuR6iaZzhgztTdCpc2Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenAI 最新发布 GPT-6.1 Terra，重点覆盖视觉推理、电脑操作和自然写作。模型支持文本、图像输入及文本输出，提供**约 105 万 token 上下文**，可在同一任务中处理长文档与视觉材料。

Plus、Pro、Enterprise 和 Edu 用户可在 ChatGPT Work 及 Codex 中使用。开发者可通过 gpt-6.1-terra 调用，标准价格为每百万输入 token 1 美元、输出 token 5 美元；工具调用使用 Responses API。模型未开放权重。

**上手门槛**

**在线使用**：🟢 低｜需相应付费计划｜在 ChatGPT Work 或 Codex 中使用

**开发接入**：🟢 低｜API 按量计费｜工具调用使用 Responses API

在线体验：<https://chatgpt.com/>

API 文档：<https://developers.openai.com/api/docs/models/gpt-6.1-terra>

发布介绍：<https://openai.com/index/introducing-gpt-6-1-terra/>

**🎙️ 流式同传**

**★ 腾讯 Hy-SimulMT**

在持续接收语音时完成中英双向翻译，支持只输出译文或交错输出原文与译文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b962a96&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYEP6mWicYdXGxHNtdZhAW2emlMIXkrKy8SwYTU53iaruRV2EPniavJzMdkWvbiaHRX8lWIxCiaQibApMmX30Ou1YgQGrkELj7d6Yqyw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

腾讯于 10 月 26 日发布 Hy-SimulMT，让中英双向同传可以**边听边译**。模型提供只输出译文的 translation-only 模式，以及交错呈现原文和译文的 Interleave 模式，适合按不同需求组织实时字幕。官方 Hy Translate 提供体验。

30B 级模型采用 Apache 2.0 许可，提供 FP8、GGUF 方案，并开放 SimulInfer 推理与 SimulTrain 训练代码。语音输出和音色克隆需要外接 TTS；搭建完整语音同传服务时，仍需组合翻译与语音合成环节。

**上手门槛**

**自行部署**：🟡 中｜30B 级模型提供量化方案｜语音同传需组合翻译服务与 TTS

模型权重：<https://huggingface.co/tencent/Hy-SimulMT-30B-A3B>

项目地址：<https://github.com/Tencent-Hunyuan/Hy-SimulMT>

**🤖 机器人控制**

**★ InternW0**

结合视频规划与快速动作执行，让机器人复用预测上下文并随新观察持续调整动作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=31f40435&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYzlAlStW8icqWwdc78zo0wvMVG89klXwrWhCqiaP6r6JW3flGv4XE3eDxLsgxIyXIZT13hIfjRxWVMztoh3icdnTiaKBf0OFKwaHI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

上海 AI 实验室开放 InternW0 的代码与权重。它将较慢的 Wan2.2 视频规划器与快速的 ActionDiT 执行器结合，复用预测上下文，并随新观察调整后续动作，让视频层面的规划衔接持续的机器人控制。

项目已公开 Base、RoboTwin、LIBERO 检查点，权重采用 MIT 许可；外部 Wan、DINO 组件遵循各自许可。**Base 仍需后训练**，使用时还要适配仿真环境和动作接口。当前开放资产未包含论文中的真实机器人及力触觉部分。

**上手门槛**

**自行部署**：🔴 高｜需组合外部视觉与视频组件｜需适配仿真环境及动作接口｜Base 初始化权重需后训练

基础权重：<https://huggingface.co/InternRobotics/InternW0-Base>

LIBERO 权重：<https://huggingface.co/InternRobotics/InternW0-Libero>

项目地址：<https://github.com/InternRobotics/InternW0>

**💻 本地对话**

**★ NVIDIA Nemotron 3.5 Bolt E4B**

在本地运行支持短回答、思考切换和多轮工具指令的文本模型，提供 64K 上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5eaa6d8e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbvfM9iaEs8FCswsRVY05SCZuic7uiaTNo5LAZknJ2xU11Qcy7Tr8nnByReE9IZXPgazDCCaibDuH8V6xmQDdrPRiagVVTpMiaXzeXho%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

NVIDIA 近期发布 Nemotron 3.5 Bolt E4B。模型基于 Gemma 4 E4B 后训练，面向多轮工具指令遵循，支持对话中的短回答与思考模式切换，并提供 64K 上下文，适合本地助手和工具调用场景。

模型拥有 8B 总参数、4B 有效参数，提供 BF16、GGUF 和 DFlash 资源，采用 OpenMDW 1.1 许可。**4GB 是特定配置目标**，实际占用随量化与上下文设置变化。模型本身处理文本，完整语音交互还需其他组件。

**上手门槛**

**自行部署**：🟢 低｜提供 GGUF，可用成熟本地框架运行｜资源占用取决于量化与上下文设置

模型权重：<https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB>

官方介绍：<https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB/>

**🎨 矢量设计**

**★ Ideogram Vector 1.0**

把文字描述或图片转换为可编辑 SVG，支持继续调整形状、颜色和尺寸。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8f3b953&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZH0M5KrZsbIJdQ9m0PgM2MWa2zwFibZ32DvR8Q5hNbb3lfzYyVKsicS9UnbYsQYjz4t1IrIAAIyFUy5L2QLGev4SvsibaMpxDEfM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Ideogram 最近发布 Vector 1.0，支持文字生成矢量图，也可将图片转换为 SVG。生成结果保留**可单独编辑的形状与颜色**，设计者可以继续调整元素，并按用途缩放，适合标志、贴纸和印刷素材制作。

这让生成后的修改可以直接围绕具体图形进行，例如调整某个形状或重新配色，再用于不同尺寸的设计。产品已提供网页入口和 REST API，可供个人创作或接入设计流程；服务按套餐或调用量付费，目前未公开模型权重。

**上手门槛**

**在线使用**：🟢 低｜普通账号注册｜按套餐付费

**开发接入**：🟢 低｜REST API 接入｜按量计费

官方网站：<https://ideogram.ai/models/vector/>

API 文档：<https://developer.ideogram.ai/v2/api-reference/vectors/generate-svg>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5d81fcac&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247503953%26idx%3D1%26sn%3D932a148077a9b56fe39dbe5d2c1ebecb)
