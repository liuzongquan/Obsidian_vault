---
title: "智谱发布GLM-5.4视觉编程模型，商汤推出SenseNova U1.6图像生成与编辑模型"
source: "机器之心SOTA模型"
category: "综合"
score: 82
published: "2026-11-24T18:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504176&idx=1&sn=7ab7d1e9dbebfbbe737a714b4c2caa4b"
tags: ["GLM-5.4", "SenseNova U1.6", "Ling-3.2-air"]
---

# 智谱发布GLM-5.4视觉编程模型，商汤推出SenseNova U1.6图像生成与编辑模型

智谱发布结合视觉理解与编程的GLM-5.4，商汤推出带图像自修正的SenseNova U1.6，另有Ling-3.2-air等模型更新。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504176&idx=1&sn=7ab7d1e9dbebfbbe737a714b4c2caa4b)

## 内容

原创 每日发现最新 2026-11-24 18:30 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9a882002&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFax9YHQfW8FM85c1GVyXIFM1VqP9IJjQkT76WQuFrh9bF1DYnAWkyBXOgN3pGhjP4xSFjqxiamBkkWh9eRHxuBgwTf8UO8fibrGY%2F0%3Fwx_fmt%3Djpeg)

通用推理与任务执行模型GLM-5.4，图文工作流模型Ling-3.2-air，健康信号处理模型LingSante-Pulse，多语翻译模型腾讯Hy-MT3，图像生成与编辑模型SenseNova U1.6，Agent记忆模型MemT-1.0-Pro，实时语音与音频理解模型Qwen-Audio-3.1-Live / Captioner。

> 11 月 24 日，今天值得关注的项目覆盖通用推理、多语翻译、图像生成、Agent 记忆与语音交互：腾讯 Hy-MT3 开放覆盖 102 种语言的翻译模型，SenseNova U1.6 引入图像自修正，MemT-1.0-Pro 将原生记忆扩展至更大规模。

**🧠 通用推理与任务执行**

**★ GLM-5.4**

结合视觉理解与编程能力，用代码制作视频、游戏和CAD内容，支持百万Token上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d8e77da5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZAmIJkQvhAdibENjI9les4DUb4cAqMM05btDpDL2BhWL5MyZPv6AibTmmsoICAtmKq8dDn6laFOoyOd67rAaWhvqM383ia6cEmLc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

11月23日发布的GLM-5.4采用**Loop Transformer**复用层计算，把视觉理解与编程结合起来。用户可以围绕视频、游戏和CAD等内容提出任务，再由模型通过代码完成制作；百万Token上下文也为处理长材料提供了空间。

目前可通过GLM Coding Plan、ZCode和网页聊天使用，适合希望在编程工作流中处理更多视觉任务的开发者。**独立API仍标注即将开放，模型权重尚未开放**，现阶段应按已上线的订阅和产品入口选择使用方式。

**上手门槛**

**在线使用**：🟢 低｜可通过网页聊天使用

**开发接入**：🟢 较低｜需订阅GLM Coding Plan｜支持兼容的编程工具

在线体验：<https://chat.z.ai>

订阅入口：<https://z.ai/subscribe>

发布说明：<https://z.ai/blog/glm-5.4>

**★ Ling-3.2-air**

处理图文输入、专业文档与终端任务，以稀疏激活模型支持工作流自动化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=796f8782&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFb8WFvlL3cffEBTlUaeBA5QF7XxKReLRCwPT43ibyiaicVeiaxzD4SqyD2Kr971ARRuTaYOz9C8245zanicggmFFnPrbgazlQtORYYU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Ling-3.2-air开放通用图文模型权重，采用MoE架构，**总参数124B、激活参数5.5B**。它面向工作流自动化、专业文档处理和终端任务；官方报告的 AutomationBench-AA 得分由 15.7% 提升至 61%，体现其在该评测任务集上的改进。

权重采用MIT许可证，适合需要自行部署、进一步适配业务流程的团队。稀疏激活并不意味着只需容纳5.5B权重：官方256K上下文部署示例使用**4张141GB级GPU**，这是示例配置而非最低要求，部署仍需充足算力。

**上手门槛**

**自行部署**：🔴 极高｜官方256K部署示例使用4张141GB级GPU｜示例并非最低配置

模型权重：<https://huggingface.co/inclusionAI/Ling-3.2-air>

**🩺 健康信号处理**

**★ LingSante-Pulse**

从心电、脑电、脉搏波及连续血糖数据中提取特征，供下游健康分析任务使用。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb5c3436&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbicYUXzicK1R36YMXBecNhSgzdriczgLiavOk1eytYrhSPlrZicz6ibtehQwtUTT7sslWRa5uomXfng1bOToMm3P5RX9nsL38nMIices%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

LingSante-Pulse面向生理时序数据，波形模型覆盖ECG心电、EEG脑电和PPG脉搏波，另有处理CGM连续血糖数据的分支。波形模型为**16.7M参数**，将原始信号转为可用于后续分析的特征表示。

代码与权重采用MIT许可证，并支持CPU推理，适合研究者和开发者把信号编码能力接入已有分析流程。模型的直接输出是**供下游任务使用的特征，而非诊断结论**；具体预测或分类任务仍需在这些特征上另行构建。

**上手门槛**

**自行部署**：🟢 低｜支持CPU推理｜输出特征供下游任务使用

模型权重：<https://huggingface.co/inclusionAI/LingSante-Pulse-1.0>

项目源码：<https://github.com/inclusionAI/LingSante-Pulse>

**🌐 多语翻译**

**★ 腾讯Hy-MT3**

翻译102种语言并遵循术语和格式指令，提供从1.8B到30B-A3B的开放模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e921249&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYzXPicaaveukjwPPWuH44sIo7IQ1GCYticZMOe4TRF6MBJg4QbDyD9Dmym1s8fe4u3iat2ic2lDUsnbysZzGPn9ALB01zlr6a3Gkw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

腾讯11月24日开源Hy-MT3，提供1.8B、7B和30B-A3B版本，支持**102种语言**。模型强调术语与格式指令遵循，可用于游戏本地化，也能串联OCR结果完成翻译；图中文字需先识别，并非直接输入图像。

官方报告称，30B-A3B在所测非思考模式模型中取得通用翻译总体最佳表现，并提供TransRubric评测。权重采用Apache 2.0许可证，另有FP8与GGUF版本；**1.8B版适合轻量部署**，选择更大模型则需要增加计算资源。

**上手门槛**

**自行部署**：🟢 低｜针对1.8B版本｜可选择GGUF权重

1.8B模型权重：<https://huggingface.co/tencent/Hy-MT3-1.8B>

项目源码：<https://github.com/Tencent-Hunyuan/Hy-MT3>

**🎨 图像生成与编辑**

**★ SenseNova U1.6**

统一图像理解、生成与编辑，通过对照指令自检再改图，修正信息图中的文字和编号。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=04f99a53&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFa2zLfSnSia3BqNhoHKlXh9vWHcSVWGgg8zvUudrb9BDBPHoB6b0oCPEw9dkCQF0LqRjRrBZM7QkIhkfPOiaTU45XYsMm7EYTxkI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

SenseNova-U1.6-8B-MoT将图像理解、生成和编辑放入同一模型。它的**自修正流程**先生成图像，再对照用户指令写出批评，最后据此修改结果，让模型把发现的问题继续交给自身的图像编辑能力处理。

本次训练重点包括信息图中的错字、乱码和编号问题，并支持美学增强。模型权重采用**Apache 2.0许可证**，提供量化版本，支持本地脚本和ComfyUI，方便开发者把生成、自检和编辑接入自己的图像工作流。

**上手门槛**

**自行部署**：🟡 中｜需加载理解与生成权重｜可选量化与显存卸载

模型权重：<https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT>

模型文档：<https://github.com/OpenSenseNova/SenseNova-U1/blob/main/docs/u1.6_model.md>

**🧠 Agent记忆**

**★ MemT-1.0-Pro**

通过动态局部记忆与可训练超记忆保存、恢复任务状态，支持持续运行的Agent。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=84bb5386&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFba2pyJ1bDicMONa0YaMLRQmWloTbjk4dZ9JvJjUpHIxM1V1zz4DdtOfnqNPkKDBglqiaic7fG89nU2serZvI5l4b1Wsxu8ibK5vKY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MemTensor 新发布 MemT-1.0-Pro，在 Nano、Flash 之后引入以 Nemotron 3 Ultra 为底座的 Pro 版本，官方标注**554B总参数、59B激活参数**。模型结合动态局部记忆与可训练超记忆，面向需要持续积累任务状态的Agent。

其记忆可保存并恢复，无需重新加载明文历史，但不应理解为对全部历史的无损、无限保存。权重以**OpenMDW 1.1许可证**开放；554B规模的BF16权重需要多卡与大内存资源，更适合有大型模型部署能力的团队。

**上手门槛**

**自行部署**：🔴 极高｜554B规模BF16权重｜需要多卡与大内存资源

模型权重：<https://huggingface.co/MemTensor/MemT-1.0-Pro>

项目源码：<https://github.com/MemTensor/MemT-1.0>

**🎙️ 实时语音与音频理解**

**★ Qwen-Audio-3.1-Live / Captioner**

让实时语音对话委派后台任务，并把音频中的说话人、音乐和环境声整理为描述。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=28d8c4c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYibAPonTUO2ph5QtZ1Lq2efe1QSMlMs4P6B82xZcGfAZLR4KZIAPp6HQqzY9uTMNHiaLK9x8A8IDayiacWyyb7WxJjafH5moMynA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

11月23日上线API的Qwen-Audio-3.1-Live支持前台持续对话，同时把任务委派给后台执行工具操作。开发者可让语音交互与任务处理配合运行，围绕**边交谈、边执行任务**的体验组织应用流程。

Captioner则面向文件音频描述，覆盖说话人、时间信息、音效、音乐和环境声，采用异步接口，**每个文件最长5分钟、最大2GB**。两者均通过API提供，未开放权重；应按实时交互或文件分析需求选择对应接入方式。

**上手门槛**

**开发接入**：🟡 中｜Live需接入实时音频与后台任务｜Captioner使用异步文件接口

Live API文档：<https://platform.qianwenai.com/docs/developer-guides/speech/qwen-audio-live>

Captioner API文档：<https://platform.qianwenai.com/docs/developer-guides/speech/audio-tagging>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=0fc1c704&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504176%26idx%3D1%26sn%3D7ab7d1e9dbebfbbe737a714b4c2caa4b)
