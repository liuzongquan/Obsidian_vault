---
title: "OpenAI发布GPT-6.2 Astra与Sol，微软推出MAI Code 2与Flash代码模型"
source: "机器之心SOTA模型"
category: "人工智能"
score: 86
published: "2026-11-18T18:32:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504132&idx=1&sn=e68f277cc596fadbefef24018f4c9e1a"
tags: ["GPT-6.2 Astra", "MAI Code 2", "CWM 2.0"]
---

# OpenAI发布GPT-6.2 Astra与Sol，微软推出MAI Code 2与Flash代码模型

OpenAI发布GPT-6.2 Astra与Sol并接入ChatGPT/Codex/API，微软同日发布MAI Code 2与Flash。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504132&idx=1&sn=e68f277cc596fadbefef24018f4c9e1a)

## 内容

原创 每日发现最新 2026-11-18 18:32 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d67f8f9e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFYR1zwN0wydjAZia15cKm3jvCrKibkV1x4X51ruPuEiclhHIZ9bdt9vIzhHdKK2oKFfhuVTrPIFick5fmibntSLxon7tq90SJWTj8HE%2F0%3Fwx_fmt%3Djpeg)

通用模型GPT-6.2 Astra / Sol，代码开发模型MAI Code 2 / Flash，决策模型Liquid d1.2 / d1.2-ultra，视频理解模型V-JEPA-LM，世界模型CWM 2.0。

> 11 月 18 日，今天值得关注的项目覆盖通用模型、代码开发、决策模型、Agent 开发、视频理解与世界模型：OpenAI 更新 Astra 与 Sol 两款模型，Liquid 为决策模型补上音频输入，openJiuwen AgentOS 则把上下文与工具执行等能力收进平台。

**🧠 通用模型**

**★ GPT-6.2 Astra / Sol**

处理图文输入，分别面向复杂专业任务与日常工作输出文字结果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c10ed7b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZyNLPTKXTEXiaycP23yqSTCoUUQibp3fzTxtJbTzBnaSt7mZ4EiagGLhtEbVMS6uFmMvVbYLqsneQpQUKNFzpNhgWdOUzGeoA4QE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenAI 于 11 月 17 日发布 GPT-6.2 Astra 与 Sol，并在 ChatGPT Work、Codex 和 API 中提供。Astra 面向复杂专业任务，覆盖代码与文档工作；Sol 面向日常任务。两款模型都支持文字和图像输入、文字输出，选择时可先看任务复杂度与工作类型。

开发者可以通过标准 API 接入，两款模型也都支持 API 的 Ultrafast 选项。这次更新同时覆盖交互产品和开发接口：既可在产品中处理任务，也可将能力接入自己的应用。目前未开放模型权重，自行部署不属于本次发布的使用路径。

**上手门槛**

**开发接入**：🟢 低｜通过标准 API 调用｜两款均支持 Ultrafast

官方介绍：<https://openai.com/index/introducing-gpt-6-2-astra-sol/>

API 文档：<https://developers.openai.com/api/docs/models>

**💻 代码开发**

**★ MAI Code 2 / Flash**

理解代码仓库、排查跨文件问题，并为高频局部编辑提供 Flash 版本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e82a60f8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYktbeQ4vicC5oOZZQpRibv9yDgNXjZ6ARIu4WYyGveh8O1Gb8Q48Fs6UdWV3NiaMoC8tgHCgpXkmPqsia9dUzc0YUclMTCSibZuUKU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

微软于 11 月 17 日发布 MAI Code 2 与 MAI Code 2 Flash，将代码任务分成不同侧重。Code 2 面向仓库理解和跨文件调试，需要联系多个文件定位问题；Flash 则侧重高频的局部编辑与代码解释，适合围绕眼前片段持续修改、询问和迭代。

两款模型已可通过 GitHub Copilot 使用，实际可选模型取决于订阅。对开发者而言，编辑器中的使用入口与平台接口的开放范围需要分别看待：Foundry 上的 Flash 仍处于有限访问预览，不能据此认为所有账户都能直接调用。

**上手门槛**

**在线使用**：🟢 低｜通过 GitHub Copilot 使用｜可选模型取决于订阅

官方介绍：<https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/>

**🧮 决策模型**

**★ Liquid d1.2 / d1.2-ultra**

结合音频等输入完成分类、定位与数量估计，返回结构化结果及概率。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea69abe0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZiahJbYmgcwDYcoicVc1p27bNPPzfP6qzHbf3opuUkwficMQScB8jZQJdJmicZH1CrsI7mGgI3gTCxozhPG2teCYzwnrE1dPXBwS8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Liquid 于 11 月 16 日更新 d1.2 与 d1.2-ultra，增加音频输入，并扩展字段读值、文本片段定位、图像框定位和数量估计等任务。它们面向的是从输入中识别信息、作出分类或判断，再把结果交给业务系统继续处理的工作。

这类模型的输出重点是结构化结果及概率，不是生成一篇长文。对于需要明确字段、目标位置或分类结果的应用，开发者可以围绕返回值组织后续流程，而不必把任务都包装成长篇问答。当前已开放 API，但尚未开放模型权重，接入路径以在线接口为主。

**上手门槛**

**开发接入**：🟢 低｜通过 API 调用决策模型

官方介绍：<https://www.liquid.ai/blog/d1-2>

控制台：<https://console.liquid.ai>

**🎞️ 视频理解**

**★ V-JEPA-LM**

结合视频表征与语言模型，识别视频中的速度、方向和事件次序变化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1fad69d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZUENcK2je5uC6e4gjyjtC0L97cRw8by5wbenic4B7nua3XpF1lZHRrBe5JYcXMjMn9AvmbvibacwYbLZibXcC2A92QRqm0YUZ7BU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

研究团队提出的 V-JEPA-LM 将冻结的 V-JEPA 2.1 视频表征与 Qwen3、Llama 等语言模型结合，覆盖 1B 至 8B 规模配置。它关注视频中的动态信息：物体怎样运动、速度如何变化，以及事件以什么顺序发生，而不只停留在画面中出现了什么。

项目通过反事实训练强化对速度、方向和次序的辨别，让这些变化进入语言模型的视频理解过程。代码与模型已公开，可供研究者进一步检查和实验；许可证需要随所用骨干分别确认，不能统一视作 Apache 许可。项目由作者团队发布，并非 Hugging Face 出品。

项目地址：<https://github.com/kkt94/Llama-V-JEPA-LM>

论文地址：<https://arxiv.org/abs/2611.17831>

**🌍 世界模型**

**★ CWM 2.0**

用代码管理场景状态与规则，再由渲染模型补充光影和视觉细节。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=feb97c8d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbPdUhoGYGAdohlNNGs81psB2fHB7L2tmoycC6LFvYPtY519e1P1a8MFYPZhWnTUDk5iaNMXPHdMD4mmozFxnF9ib1c7DCPBayB0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

11 月 18 日的报道介绍了蚂蚁、西湖大学和浙江大学合作的 CWM 2.0。系统用代码管理物体状态、场景规则与镜头，生成结构化 Proxy，再由 Invoker-Render 补上光影和细节，将场景控制与画面呈现分成两个环节。

项目包含四步因果流式与离线双向两种路径。报道展示了赛车场景连续生成 30 分钟的示例，但这一时长不能推广为所有场景的保证。目前模型索引可见 33B 条目，官方模型页的具体内容尚未核实，因此暂不据此判断完整运行流程、许可证或部署资源要求。

相关报道：<https://www.xinfinite.net/t/topic/23844>

模型地址：<https://huggingface.co/inclusionAI/invoker-render-1.0>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c7074024&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504132%26idx%3D1%26sn%3De68f277cc596fadbefef24018f4c9e1a)
