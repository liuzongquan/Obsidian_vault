---
title: "百度开放ERNIE-5.5-Flash-Preview权重，Cognition发布SWE-2.1编码模型"
source: "机器之心SOTA模型"
category: "综合"
score: 84
published: "2026-11-25T19:13:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504190&idx=1&sn=a68469ceff47d4024a2ad6808b3ea7d5"
tags: ["ERNIE-5.5-Flash", "SWE-2.1", "1M上下文"]
---

# 百度开放ERNIE-5.5-Flash-Preview权重，Cognition发布SWE-2.1编码模型

百度开放ERNIE-5.5-Flash-Preview权重，280B总参数14B激活支持1M上下文；Cognition更新SWE-2.1编码模型。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504190&idx=1&sn=a68469ceff47d4024a2ad6808b3ea7d5)

## 内容

原创 每日发现最新 2026-11-25 19:13 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=478c308a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUibyxhuYSuFYA0p0GvsOcZHflUJIKF5OvsiaCwGdUkM0HibHgeDzHscEvC9BXL5OPNFHqv7Be0V7WUdgcH4nbo1DTZSdEmiaKxS9ViaKNScibKxuU%2F0%3Fwx_fmt%3Djpeg)

推理与工具调用模型ERNIE-5.5-Flash-Preview，多语言推理模型Raon-1 mini，编程智能体模型SWE-2.1 / SWE-2.1 Lightning，本地部署量化模型Hy4-flash GGUF，本地编程智能体模型Ternary Bonsai 2.5 27B，游戏本地化工具TiMi峡谷游译官，运行时安全工具Shirudo。

> 11 月 25 日，今天值得关注的项目覆盖推理与工具调用、编程智能体、本地模型部署、游戏本地化和运行时安全：百度开放 ERNIE-5.5-Flash-Preview 权重，Cognition 更新长任务编码模型 SWE-2.1，Shirudo 尝试在正式补丁到来前阻断特定漏洞的利用路径。

**🧠 推理与工具调用**

**★ ERNIE-5.5-Flash-Preview**

在百万 token 上下文中处理长材料，开放可用于推理部署与微调的模型权重。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6e2fe5ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFb9ddOPJmO0897ib5q7v8CsLERoIYokDdmiahSbrF633aFeT3tjj1ibLDVGEf52HPOXXUHuqdcOh87A8zefBK9jqL00qwP58CCd8g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

百度近期开放 ERNIE-5.5-Flash-Preview 权重。模型总参数 280B、激活参数 14B，支持 1M token 上下文，面向长材料处理等任务。此次发布的是**经过后训练的检查点**，并非未经后训练的 Base 模型。

权重提供混合精度、FP8 和 BF16 等版本，其中 BF16 更适合继续微调，可通过 SGLang 或 vLLM 部署。Apache 2.0 许可仅适用于此次 Preview，不能套用于使用自有许可证的 Base；模型规模也意味着自建服务需要较大的多卡资源。

**上手门槛**

**自行部署**：🔴 极高｜280B 总参数｜需要大规模多卡资源

模型权重：<https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview>

**★ Raon-1 mini**

按任务调整六档思考强度，支持多语言理解与工具调用，并提供单卡量化部署路径。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ce789991&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbbqhB33iaVBhW6TQVLIbpoU3oTjJ9uiaPJmntSHJpCnfa2etOZIzCcH70liaWfgZMz35SD7BVM1pO7goxicvzf9mTswic865rzSVbE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

KRAFTON 的 Raon-1 mini 已提供正式版模型权重，与此前 Preview 区分。模型总参数 28.8B、激活参数 4.3B，支持 262K token 上下文，覆盖韩语、英语、中文等语言，并支持工具调用。六档思考设置包含关闭思考，便于按任务调节推理开销。

模型采用 Apache 2.0 许可。官方给出 NVFP4 量化模型在 **32GB RTX 5090** 上运行的路径，也提供面向苹果设备的 MLX 方案。部署时需适配官方推理分支；这些路径让本地工具型助手有了选择，但不能直接把量化示例当作所有版本的硬件要求。

**上手门槛**

**自行部署**：🟡 中｜官方量化路径支持单卡 32GB｜需适配官方推理分支

模型权重：<https://huggingface.co/KRAFTON/Raon-1-mini>

**💻 编程智能体**

**★ SWE-2.1 / SWE-2.1 Lightning**

通过工具反馈推进长时间编码任务，并提供采用同一模型的高速推理版本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8d62c07&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFaTdUkHbicTOPB0romFbxSaSXTM5tOntTVrDyN3ZQ6GqambaqM08tAjLuBibxetSiapGB6gicwdmHGqqibKx4vaqf9pB2m4xnKCrAwE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Cognition 于 11 月 24 日发布 SWE-2.1 及 Lightning 版本，基于 Kimi K3 进行纯强化学习训练。更新重点是长时间编码过程中利用工具反馈、从失败中恢复并继续推进任务，使模型更适合需要多轮修改、验证和修复的开发工作。

Lightning 由 Cerebras 提供推理，使用同一模型，官方称速度可达 **10 倍**。SWE-2.1 可在 Devin Desktop、Cloud 和 CLI 中使用，尚未公开模型权重。开发者可从 CLI 接入编码流程，但需要登录 Devin；速度数据来自官方，实际体验仍受任务和工具执行耗时影响。

**上手门槛**

**开发接入**：🟢 较低｜Devin CLI 可用｜需登录 Devin

CLI 地址：<https://devin.ai/cli>

发布说明：<https://cognition.com/blog/swe-2-1>

**🛠️ 本地模型部署**

**★ Hy4-flash GGUF**

将 224B 模型量化为多种 GGUF 版本，结合 SSD 分层加载探索高内存 Mac 部署。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0ad1cabb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFazApq2cwmnE8z1bWMkK9FTlvibVyFSygwdCIt09BwiaOLJLPG51HLibVQYzzXKBlOBF26Cp7amsj8JVEq7Knh0yVdicz0uPxLngBU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

AngelSlim 发布 Hy4-flash 的 GGUF 量化权重，为 224B 模型提供 Q4\_K\_M、SPARK-4Bit、SPARK-4Bit-Fast、Q3\_K 和 IQ2-AH 五种方案。不同版本在体积和精度之间取舍，适合有本地大模型运行需求、愿意进一步配置推理环境的开发者。量化权重使用仍需遵循 Hy4 flash 的模型许可。

最小文件仍为 **125.73GiB**，这一数字是模型文件大小，不是运行内存要求。官方展示了借助 Strata 从 SSD 分层加载，在 64GB Mac mini M4 Pro 上运行的方案。当前 llama.cpp 路径还依赖指定的未合并 PR 分支，部署需同时考虑大容量磁盘、分层卸载和分支适配。

**上手门槛**

**自行部署**：🔴 高｜需大容量磁盘和分层卸载｜依赖官方指定推理分支

模型权重：<https://huggingface.co/AngelSlim/Hy4-flash-GGUF>

**★ Ternary Bonsai 2.5 27B**

用三值权重压缩 27B 模型体积，支持本地编程智能体的多轮工具调用与任务恢复。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd1e26bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZUxicfveeU30E7Iadlg2toWEqBEAqibn2z1xIV61jkiaF2dgMHgxvu8kcia0EjmKjC64bbvE20sLfOA7GX6U0b5b4m3ia2sNiaDUaOA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

PrismML 于 11 月 24 日发布 Ternary Bonsai 2.5 27B，基于 Qwen3.8 27B，采用三值权重将模型体积压至约 **5.9GB**。本次更新强调多轮工具反馈、失败恢复和长任务执行，面向需要在本地处理私有代码的智能体工作流。

模型采用 Apache 2.0 许可，可通过 llama.cpp 在 NVIDIA、Intel GPU 上运行，也提供苹果设备的 MLX 路径。较小的模型文件降低了下载与存储负担，但 5.9GB 不等于完整运行内存；实际部署还需为上下文缓存等开销留出空间。

**上手门槛**

**自行部署**：🟢 较低｜模型文件约 5.9GB｜需另留上下文运行内存

模型权重：<https://huggingface.co/collections/prism-ml/bonsai-25-27b>

发布说明：<https://prismml.com/news/prismml-launches-ternary-bonsai-2-5-27b>

**🎮 游戏本地化**

**★ TiMi 峡谷游译官（TiMiHOKGameTranslator）**

采集游戏界面并按目标语言重渲染，串联翻译质量检测、人工审核与问题回归。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b994ae9e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZhb0UyrWIMBib76jRhFkh9iaI6Fa0QMIJ52lPKGMh9t2zlVPor6Hwx90AfMcfWiczksvQGFeV1nzyGWvDoau2BLFwGaVKAtjeQsY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

腾讯游戏天美 L1 工作室《王者荣耀》项目组的 TiMiHOKGameTranslator 已适配 Hy-MT3。工具从 Unity 或 UE 工程采集界面树、文本 key 和截图，建立一次中文基线后，在编辑器中按目标语言重渲染，让翻译后的文本能够结合真实界面检查。项目采用 Apache 2.0 许可。

配套 LQA 平台检测漏译、错译、文本超框和界面重叠，再衔接人工审核、问题提单与回归验证。它覆盖从文字到界面呈现的检查链路，**仍需人工终审**。落地时要把采集与还原插件接入游戏工程，并配置 Web 平台及 AI 服务，更适合已有研发和本地化流程的团队。

**上手门槛**

**自行部署**：🟡 中｜需将插件接入游戏工程｜需配置平台及 AI 服务

项目地址：<https://github.com/Tencent/TiMiHOKGameTranslator>

**🛡️ 运行时安全**

**★ Shirudo**

向运行中的 Linux 服务加载临时防护，在不重启服务的条件下阻断特定漏洞路径。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e0fe4cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZQlZ4jfN0L6Q6GpQsDribHqqCPrg6mW6Z7bYicfib6AlUetKZWvSnkayAbctia3lYR8m3TicHwPMwqcL4tKBbpLiaTlqDlsBcN9Z3ZQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenAI 与 Cisco 于 11 月 23 日发布 Shirudo，为 AI 智能体和安全团队提供基于 Linux eBPF 的运行时防护工具。团队可生成、测试临时防护规则，观察其对正常业务的影响，再由运维人员批准部署。官方展示了 Codex 生成的规则阻断针对运行中 Elasticsearch 服务的 Java4Shell 利用尝试。

这类防护可以在不重启服务的条件下争取修复时间，但**不能替代永久补丁**。项目以 BSD 2-Clause 开源，BPF 部分采用 BSD/GPL 双许可。由于涉及 Linux 内核级防护，实际接入还要处理签名、加载权限及系统适配，适合具备运行时安全和运维能力的团队评估。

**上手门槛**

**自行部署**：🔴 高｜涉及 Linux 内核级防护｜需适配签名加载和系统权限

快速入门：<https://docs.shirudo.dev/start/quickstart.html>

项目源码：<https://github.com/shirudo-dev/shirudo>

官方介绍：<https://openai.com/index/introducing-shirudo/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=161a4b79&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504190%26idx%3D1%26sn%3Da68469ceff47d4024a2ad6808b3ea7d5)
