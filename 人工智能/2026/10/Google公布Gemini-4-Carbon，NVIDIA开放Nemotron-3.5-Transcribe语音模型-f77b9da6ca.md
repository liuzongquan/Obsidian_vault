---
title: "Google公布Gemini 4 Carbon，NVIDIA开放Nemotron 3.5 Transcribe语音模型"
source: "机器之心SOTA模型"
category: "人工智能"
score: 85
published: "2026-10-29T18:34:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503978&idx=1&sn=6ac91cc06c8273c4148d547cbd74d9ef"
tags: ["Gemini 4 Carbon", "Nemotron 3.5", "受限开放"]
---

# Google公布Gemini 4 Carbon，NVIDIA开放Nemotron 3.5 Transcribe语音模型

Google公布受限开放的编程与代码安全模型Gemini 4 Carbon，NVIDIA开放Nemotron 3.5 Transcribe权重。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503978&idx=1&sn=6ac91cc06c8273c4148d547cbd74d9ef)

## 内容

每日发现最新 2026-10-29 18:34 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=268c8cc9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFYUxPiaPgA855DPjiajA8ViaJAtA8eFzAXCKYr1H7cTPtZtlHraOWfKlicPYRKK4r9RTjuINwrXbUTOlbx5kYZV6DMLorMvxlGTkOI%2F0%3Fwx_fmt%3Djpeg)

编程与代码安全模型Gemini 4 Carbon，语音识别模型NVIDIA Nemotron 3.5 Transcribe，文档解析模型SoMark OXR-1.0，文本生成模型Clover-35B-A3B-Preview，机器人控制模型X-Era AI E0.5，编程模型Particle-1，编程Agent模型Apex-35B-V1.0。

> 10 月 29 日，本期关注近期更新与补收项目，覆盖编程 Agent、语音识别、文档解析和机器人控制：Google 公布 Gemini 4 Carbon 的受限开放安排，NVIDIA 开放支持长录音的 Nemotron 3.5 Transcribe 权重，Clover 则探索块内并行生成文本的扩散路线。

**⚡ 编程与代码安全**

**★ Gemini 4 Carbon**

增强编程、长程 Agent 和网络安全防御能力，目前面向部分受信任伙伴开放。

![Gemini 4 Carbon](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e1b6422&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYnlibXkQ71FeP49NK0ltMcMFNs5gR76vZ1dpvqBibttMtWA2ZhxiaXv0ETtKn52dPMlibiaVgeHBaC1mrsD9rSVbR8j09PWblYtdxk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Google 于 10 月 28 日公布 Gemini 4 Carbon，重点增强编程、长程 Agent 和网络安全防御能力。它面向的不只是单次代码问答，也包括需要持续推进的 Agent 任务与安全防御工作。

当前开放范围限于**部分网络安全防御人员及 Fairwind 受信任伙伴**。公众、一般开发者和消费者尚不能接入，模型权重也未公开；现阶段更适合作为能力进展观察，而非可立即接入的开发选项。

**上手门槛**

官方介绍：<https://blog.google/>/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/

**🎙️ 语音识别**

**★ NVIDIA Nemotron 3.5 Transcribe**

处理最长一小时录音，支持 40 种语言的转写、翻译、说话人区分与音频问答。

![NVIDIA Nemotron 3.5 Transcribe](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a1a85a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaZHgrpsWxr90FsjbFJyq9NcibbiaNmr8ZYAxA1DH9DOyMfiaibtYpF3tMnKQEAd5Ng7zdVKXaZGkxhAzsJGtc60w3hYSqex44YDYg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

NVIDIA 于 10 月 28 日开放 Nemotron 3.5 Transcribe 权重，将转写、翻译、说话人区分和音频问答放进同一模型。它支持**40 种语言、最长一小时录音和 65,536 上下文**，适合围绕完整录音提取信息；当前并非实时流式识别方案。

计入音频编码器后，模型总参数约 34B、激活参数约 4.3B，提供 BF16、FP8 和 NVFP4 版本，采用 OpenMDW 1.1 许可证。参考部署使用单卡 H100 80GB，可通过 NeMo Speech 适配 vLLM；官方针对优化 NIM 的测速结果，不能直接当作开放实现的运行性能。

**上手门槛**

**自行部署**：🔴 高｜参考单卡 H100 80GB｜通过 NeMo Speech 适配 vLLM

模型权重：<https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B>

官方介绍：<https://huggingface.co/blog/nvidia/nemotron-transcribe-granary>

**📄 文档解析**

**★ SoMark OXR-1.0**

把 PDF 和文档图片解析为含坐标的 Markdown 或 JSON，覆盖表格、公式与化学结构。

![SoMark OXR-1.0](https://wechat2rss.bestblogs.dev/img-proxy/?k=ce1fd722&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYmWNicIrApR7Exia7pBPskBKMc1jk3beykD7Xicue174tbyIpQt8Ic6QrQGyKIxe7JlibknP1StHS3UicN3gL56lVI0UvrfXgtpXJQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

本期补收 SoMark OXR-1.0。它将 PDF 和图片转换为 Markdown 或 JSON，并保留元素坐标，支持表格、公式、化学结构、代码等 13 类元素。版面分析组件可以替换，便于按文档类型调整解析流程。

项目提供免费 Demo，以及无需注册或密钥的免费 API，但 API **需要排队、不保证稳定，不建议用于生产**。本地部署可从 24GB 显存的低并发场景起步，长文档和并发处理推荐 48GB 以上。

代码和权重采用自定义 OXR 许可证。关联方合并融资或年收入超过 200 万美元时需商业许可，竞争性托管 API 需单独授权，**不能按标准 Apache 许可证理解其商用范围**。

**上手门槛**

**在线使用**：🟢 低｜免费 Demo

**开发接入**：🟢 低｜免费 API 需排队｜不保证稳定，不建议生产使用

**自行部署**：🟡 中｜24GB 显存起步｜长文档或并发推荐 48GB 以上

在线体验：<https://free-oxr.somark.ai>

API 文档：<https://docs.somark.ai/api-reference>

模型权重：<https://huggingface.co/SoMarkAI/OXR-1.0>

项目源码：<https://github.com/SoMarkAI/OXR>

**🧠 文本生成**

**★ Clover-35B-A3B-Preview**

通过块内并行填充 token 生成文本，开放 35B 参数的扩散 MoE 模型预览版。

![Clover-35B-A3B-Preview](https://wechat2rss.bestblogs.dev/img-proxy/?k=2aa99c75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbbdEiaH8kiaWwVT5YzTPRVFH5KwQ2Pf8yCiadyvX96XiaDfWKx1vkicOTDQRRRlq9hAicSd1Voc40yQ1fubKyxtSp3Ug7Bvr3KcBxYM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

DiffuSpace 于 10 月 28 日发布 Clover-35B-A3B-Preview。它基于 Qwen3.6-35B-A3B 衍生，采用文本扩散 MoE 路线，总参数 35B、激活参数 3B，支持 128K 上下文。其生成过程在文本块内并行填充 token，为探索不同于逐 token 生成的推理方式提供了开放实现。

权重采用 Apache 2.0 许可证，**Transformers 自定义推理实现已开放**。BF16 权重约 69GB，运行还需额外推理显存；仓库中的 SGLang、llama.cpp 代码及配置说明仍待补充，暂不能视为现成可用的部署路线。

**上手门槛**

**自行部署**：🔴 高｜BF16 权重约 69GB，另需推理显存｜使用官方 Transformers 实现

模型权重：<https://huggingface.co/Diffuspace/Clover-35B-A3B-Preview>

项目源码：<https://github.com/DiffuSpace/Clover-35B-A3B-Preview>

发布介绍：<https://diffuspace.ai/blog/clover-35b/>

**🤖 机器人控制**

**★ X-Era AI E0.5**

结合视觉、语言和机器人状态，联合预测机器人动作与未来三维几何。

![X-Era AI E0.5](https://wechat2rss.bestblogs.dev/img-proxy/?k=56314234&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbytX8mkibsJCichDibagl7C7uhb501xx23IlK8fcw5mxzH7GicKAh0TGicDibsibJRmA3dKibIZwOVZWIOHIYAPibJwGfSV7RdL9KIrwWI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

E0.5 是视觉世界动作模型（VWA），输入视觉、语言和机器人状态，**联合预测动作与未来三维几何**，并非仅生成未来视频。其配置涉及三个视角、14 维关节状态和 32 步动作块，将环境理解与机器人控制放进同一预测任务。

项目已开放代码、RoboTwin 策略 checkpoint、具身预训练 VGGT 和数据。独立推理支持单 GPU，但接入真实机器人或 RoboTwin 仿真仍需较多适配工作。代码采用 MIT 许可证，VGGT-Omega 则包含非商业研究限制，因此不能将整套模型与资源概括为可自由商用。

**上手门槛**

**自行部署**：🔴 高｜独立推理支持单 GPU｜需机器人或 RoboTwin 环境适配

模型权重：<https://huggingface.co/X-EraAI/e05-robotwin>

项目主页：<https://www.x-era.ai/e05/index.html>

项目源码：<https://github.com/X-EraAI/e05>

**💻 编程模型**

**★ Particle-1**

围绕软件工程任务优化推理和工具调用，在官方评测中减少输出 token。

![Particle-1](https://wechat2rss.bestblogs.dev/img-proxy/?k=95a568c6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFaxshQibooCxDtWJz5diclUSSMc18IgU6hB1b4Z9GAAnpHrL37BHueMbXiatfDAjBfkw7MKwlZnfhCexE2UK0rsqJuNggRe0XyWmQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Particle 于 10 月 28 日发布 Particle-1，在 DeepSeek V4.1 Flash 基础上进行软件工程后训练。训练同时考虑任务成功率和输出 token 奖励，引导模型调整推理与工具调用过程，减少完成任务时的输出开销。

官方公布的四项评测中，输出 token 减少**28.4%—52.2%**，成功率位于基座模型的置信区间内。这些结果对应特定评测，不能推导为所有任务都会提速。当前官方 API 已可用，按 token 计费，模型权重尚未公开。

**上手门槛**

**开发接入**：🟢 低｜官方 API 已可用｜按 token 计费

API 文档：<https://docs.particle.ai/>

发布介绍：<https://particle.ai/blog/introducing-particle-1>

**★ Apex-35B-V1.0**

面向编程 Agent、科学计算与机器人仿真，开放支持 262,144 上下文的 MoE 模型。

![Apex-35B-V1.0](https://wechat2rss.bestblogs.dev/img-proxy/?k=050ac4c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZrcs6hxMWYRjQIFzmUlLfpwwMkCuRKmfibfrur3h5bS14ESzkMlU5l6e1xTptEkn3QRFqk2Xhqx4z3HUooLmAmGoRpBKrPArZw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Apex-35B-V1.0 在 Qwen3.6-35B-A3B 基础上进行中训练与后训练，总参数 35B、激活参数 3B，支持 262,144 上下文。模型面向编程 Agent、科学计算和机器人仿真；Apex Research 参与数据构建、实验和训练优化，这一过程不代表模型在运行时会自行修改权重。

项目采用 Apache 2.0 许可证开放权重，同时提供官方 GGUF 量化版本。BF16 权重约 72GB，**BF16 完整上下文的单卡参考配置为 141GB 以上显存**，也可考虑多卡部署。选择量化版本时仍需结合可用资源评估，不能仅按激活参数量判断显存需求。

**上手门槛**

**自行部署**：🔴 极高｜BF16 完整上下文参考单卡 141GB 以上｜官方另提供 GGUF 量化路线

模型权重：<https://huggingface.co/Apexintelligence-AI/Apex-35B-V1.0>

量化权重：<https://huggingface.co/Apexintelligence-AI/Apex-35B-V1.0-GGUF>

官方介绍：<https://www.apexin.com/apex-35b/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=fcdeaf20&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247503978%26idx%3D1%26sn%3D6ac91cc06c8273c4148d547cbd74d9ef)
