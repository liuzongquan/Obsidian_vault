---
title: "Google发布Gemini 4 Neon多模态模型，商汤推出SenseNova-Loop-9B正式版"
source: "机器之心SOTA模型"
category: "人工智能"
score: 84
published: "2026-11-19T18:32:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504143&idx=1&sn=f74ec6ffb0b3cf4789f9ba8ac9ed2ab4"
tags: ["Gemini 4 Neon", "SenseNova-Loop-9B", "百万上下文"]
---

# Google发布Gemini 4 Neon多模态模型，商汤推出SenseNova-Loop-9B正式版

谷歌发布Gemini 4 Neon，支持100万token上下文与多模态输入；商汤SenseNova-Loop-9B转正式版并提供量化版本。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504143&idx=1&sn=f74ec6ffb0b3cf4789f9ba8ac9ed2ab4)

## 内容

原创 每日发现最新 2026-11-19 18:32 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2dd0ae15&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFbWrrRPAbwEzCS28jXT6Tgno9icYFcF2Mq9gtUZ2gfTwIqMSgublThstA7oMcaEDNbvEibLBFefUvAd8icn18zuteyCeLibnzdsORc%2F0%3Fwx_fmt%3Djpeg)

多模态理解模型Gemini 4 Neon，多模态模型SenseNova-Loop-9B，通用智能体模型Hy4 flash，端侧语言模型Aion-1.0-Instruct-2.3B，编程Agent模型DaisyRose-27B，蛋白质研究模型Tetra-1 Preview，视频生成模型FastFrames。

> 11月19日，今天值得关注的项目覆盖多模态理解、端侧语言处理、编程 Agent、蛋白质研究和视频生成：谷歌发布 Gemini 4 Neon，腾讯开放 Hy4 flash 权重，SenseNova-Loop-9B 正式版进一步补充量化版本。

**🧠 多模态理解**

**★ Gemini 4 Neon**

结合百万级上下文与多模态输入，处理复杂编程、分析和专业工作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b89636b0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYsjqK8cFVp5ecW3AKcAqVR8PFFW87FF6eOgGPlYl8YSxxTLmdyBUlw8eEibRRJQJiciaCIrsHfCYnMVNQ1GMmG2XxYKJKgibQVWAk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

谷歌于11月18日发布 Gemini 4 Neon，面向复杂编程、分析和专业工作。模型支持 **100 万 token** 上下文，可接收 PDF、图表、表格、音频和视频等材料，让跨格式资料进入同一轮任务处理，适合需要结合多种信息开展分析的工作。

目前，Google AI Pro、Ultra 订阅用户可在 Gemini 应用中选择 Neon，开发者可通过 AI Studio 的付费 Gemini API 接入。模型也已进入 Google Antigravity，用于多文件调试、重构和持续调用工具的编程任务。本次通过云端产品及 API 提供，尚未开放权重。

**上手门槛**

**在线使用**：🟢 低｜需 Google AI Pro 或 Ultra 订阅

**开发接入**：🟢 低｜通过付费 Gemini API 接入

在线入口：<https://gemini.google.com/>

发布说明：<https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/>

开发入口：<https://aistudio.google.com/>

**★ SenseNova-Loop-9B**

以循环共享层处理图文输入，用 9B 参数支持最长 512K 上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6e6e9f04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFa4qrBiaiaTFTL74E8jz3EVadcZNa79vEayxPRIjNymicYYWQca3ficZB6DCoxjtPNxTkvmjoegwtX6czxfaXUlDwlnp1PsuialZTvY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

SenseNova-Loop-9B 于11月17日发布**正式版**，此前已在10月31日推出预览版。模型接收图像和文字并输出文本，支持 512K 上下文。其循环结构复用中间层，让 32 个物理层完成相当于 56 层的执行深度，在参数规模与计算深度之间采用不同于直接堆层的设计。官方报告，正式版在所列七项评测中均优于预览版，改进覆盖 Agent、编程与数据分析。

11月18日，官方进一步提供 AWQ、GGUF 量化版本。采用 4bit 权重和 8bit KV 缓存时，256K 上下文的显存占用官方估算约 15GiB，可作为长文档部署的资源参考。模型采用 Apache 2.0 许可证，主仓库下载需登录并接受访问条件。

**上手门槛**

**自行部署**：🟢 较低｜量化配置下 256K 上下文官方估算约 15GiB 显存｜下载需同意模型访问条件

模型地址：<https://huggingface.co/sensenova/SenseNova-Loop-9B>

**★ Hy4 flash**

处理长文档、幻灯片和检索任务，为日常 Agent 提供百万级上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a13663af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYjThws7oeXQsRDON7soGIDpq9onw0hRaVMQiaPQeYjUrAQ7QfBXVTCMnjqCNvtgk1NupOdwJyOZ4Eiao143T5776MxeZIOq2iaDc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

腾讯此次**开放 Hy4 flash 权重**，补上此前 API 服务之外的部署路径。模型支持图文输入、文本输出和 100 万 token 上下文，面向文档、幻灯片、检索及日常 Agent 工作；对于复杂、长程的软件工程任务，官方仍更建议选择 Hy4。

模型卡标注总参数量为 220B，其中包含 64B Engram，每个 token 约激活 12B 参数。较少的激活参数不等于只需加载同等规模的权重，部署资源仍须按完整模型评估。权重采用 Tencent-HY-License；希望直接集成的开发者也可继续使用兼容 OpenAI 接口的 API。

**上手门槛**

**开发接入**：🟢 低｜提供 OpenAI 兼容 API

**自行部署**：🔴 极高｜总参数 220B，须按完整权重规模评估资源｜采用 Tencent-HY-License

模型权重：<https://huggingface.co/tencent/Hy4-flash>

API 入口：<https://cloud.tencent.com/tokenhub/hy4-flash-en>

**📱 端侧语言模型**

**★ Aion-1.0-Instruct-2.3B**

在本地完成摘要、改写和对话，支持包括中文在内的八种语言。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b4a96ad&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFboicJ5KIA7TLs4fnPhTKpCD5ZCG6Eyywfib9f9zL3C6rsdwY52dpsb5T2MccSZpVfIR6upGydNicicKicXJwXicPDMndAeH9UNvo1wk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

微软 Windows Applied Sciences Group 发布 Aion-1.0-Instruct-2.3B，面向端侧摘要、改写与对话。这个 **2.3B 参数**的小语言模型覆盖中文、英文、日文、德文、法文、西班牙文、葡萄牙文和意大利文，适合评估本地语言功能。

本次在 Hugging Face 提供的是供开发者研究和评估的未量化版本，采用 MIT 许可证，量化版本尚待后续发布。微软计划让进一步优化的版本在 2027 年1月底成为 Windows 系统小模型；这一安排属于未来计划，当前发布并不代表它已经内置于 Windows。

**上手门槛**

**自行部署**：🟢 低｜2.3B 参数，支持本地运行｜当前开放未量化版本

模型地址：<https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B>

**💻 编程 Agent**

**★ DaisyRose-27B**

通过长程任务强化学习，提高模型执行终端与软件工程任务的能力。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=250525a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYZ7NLiangQgf7cVnMePQFrg7FFJSN3Hh0FGtljtvXXmicDsHFDC49byaO0icOacjPdhO8t5OCYx4IR6AlM3NvFUfuPTH53b05or4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

RadixArk 于11月18日发布 DaisyRose-27B，基于 Qwen3.8-27B，使用 Miles 开展强化学习。训练围绕 **1200 个精选长程 Agent 任务**组织，关注模型在多步执行中的表现，面向需要持续操作终端、推进软件工程任务的使用场景。

在项目方公布的 Terminal-Bench 4.1 测试中，pass@1 从基础模型的 5.6% 提高到 12.0%；该结果使用开启摘要的内部 mini-swe-agent，每题运行八次统计。本次以 Apache 2.0 许可证开放 BF16、FP8 和 NVFP4 权重，便于开发者按运行环境选择精度。

**上手门槛**

**自行部署**：🟡 中｜27B 参数，提供 FP8、NVFP4 等版本

发布说明：<https://www.radixark.com/blog/daisyrose-27b>

模型权重：<https://huggingface.co/RadixArk/DaisyRose-27B>

**🧬 蛋白质研究**

**★ Tetra-1 Preview**

结合蛋白质结构与语言推理，探索功能状态和隐藏口袋并给出解释。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b189df2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYIuEibQHdPCu4icl0ibTjmQrVVoS53CdBedAx5sr1VwciaiaeQDEeddwWQ0iaVFwCTAc5uGxcqQXZF25yqcZHMbLvVjwU9kp1zzgAx8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

SimpleX 本源智简于11月10日发布 Tetra-1 Preview，本期补充收录。研究者提交蛋白质序列、可选配体和自然语言问题后，系统会提出机制假设、构建结构并进行多轮修正，将**结构与语言放在同一推理链**中，最后给出结构结果及解释。

它适合围绕特定蛋白质的功能状态或隐藏口袋开展研究，官网展示了 PTP1B 等案例。目前采用申请制研究预览，任务排队后离线执行，结果链接通过邮件送达，通常需要数小时；使用方式是提交研究任务并等待结果，而非实时对话，模型权重尚未公开。

**上手门槛**

项目说明：<https://simplexfoundry.com/tetra-1/>

研究预览申请：<https://simplexfoundry.com/tetra-1/apply/>

**🎬 视频生成**

**★ FastFrames**

通过自回归两步扩散与解码优化，降低 480p 视频生成的延迟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d9d4aeac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbK5VIFibEpOCaM8WXrhy0fWUuZaqPDjHIEag73icf7Rh0ick8Yk3uM3uVT2LsOmkSPnFomtaEInHHgjWtzDKCJ2Ccsa6uiayIVQ18%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Apple 与 Cornell 公开 FastFrames 的代码和权重，提供 **1.3B 的 S 版及 14B 的 L 版**。项目采用自回归两步扩散生成 480p 视频，并优化像素解码和 KV 缓存。官方在单张 B200 上测得 S 版约 36 毫秒的生成步延迟，不含文本编码、传输与显示；这一指标不是整段视频的生成时间。

官方生成脚本默认输出 832×480、81 帧、16fps 的视频，适合探索低延迟生成及交互式应用。代码采用 Apple Sample Code License，权重采用 Apple AMLR 许可证；配套 LingBot 演示另受上游非商业许可约束，使用时需分别查看授权范围。

**上手门槛**

**自行部署**：🟡 中｜需组合模型组件并使用 NVIDIA GPU｜代码、权重及演示分别适用相应许可证

项目代码：<https://github.com/apple-aiml-research/ml-fastframes>

模型权重：<https://huggingface.co/apple/FastFrames-S>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4206862a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504143%26idx%3D1%26sn%3Df74ec6ffb0b3cf4789f9ba8ac9ed2ab4)
