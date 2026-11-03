---
title: "深度原理开放Hydrogen-1.0科学模型，微软发布Mage-VL-Cowork电脑操作模型"
source: "机器之心SOTA模型"
category: "综合"
score: 77
published: "2026-11-03T18:32:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504019&idx=1&sn=a05b56376e52dfa306c75dc1fe279207"
tags: ["Hydrogen-1.0", "Mage-VL-Cowork", "CoworkOS"]
---

# 深度原理开放Hydrogen-1.0科学模型，微软发布Mage-VL-Cowork电脑操作模型

本期SOTA模型精选：Deep Principle开放科学模型Hydrogen-1.0权重，微软发布4B电脑操作模型Mage-VL-Cowork。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504019&idx=1&sn=a05b56376e52dfa306c75dc1fe279207)

## 内容

原创 每日发现最新 2026-11-03 18:32 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=58ba44a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUibyxhuYSuFYuQQoMiabYp9qsKMnh4GXAUYlljiaN6ewlyFEoBsUUalJ87vvGJKgF27icjibZhrhULg0ceiadQEc0eJS8eeN6nCmMefrTBcWQ1X0E%2F0%3Fwx_fmt%3Djpeg)

本期精选Hydrogen-1.0、Mage-VL-Cowork、CoworkOS，补收Xiaomi-OCR-0与Wuli MiniMax-H3 Turbo。

> 11 月 3 日，本期从近期项目中精选科学推理、电脑操作、人机协同、文档解析与有声视频生成能力：Hydrogen-1.0 开放科学模型权重，Mage-VL-Cowork 将图形界面与终端操作纳入统一策略，MiniMax-H3 Turbo 提供少步数有声视频生成适配。

**🔬 科学推理**

**★ Hydrogen-1.0**

围绕化学、材料与生命科学问题开展推导、实验规划和工具协同。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dae41a5d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbNtdoHO4zwtUDdGMQPcwfXn9ibqNgNL0BZJtibC8SFlnm9seTlxsTT6WSL4riapomnAZcIYLoOGL31bhCaShyJicZnCicZ6KeXb53o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Deep Principle 基于 GLM-5.3 进行科学后训练，推出 Hydrogen-1.0。它面向化学、材料与生命科学任务，将科学问题推导、实验规划与工具协同纳入模型能力，适合探索需要多步分析的科研工作流。

**模型权重采用 MIT 许可开放**，但训练数据与完整训练配方尚未全部公开。项目提供 BF16，以及面向 NVIDIA Blackwell 的 NVFP4 和 AMD MI350X、MI355X 的 MXFP4 版本；量化格式对应具体硬件，部署仍需承担大型模型的资源要求。

**上手门槛**

**自行部署**：🔴 极高｜需大型模型推理资源｜NVFP4/MXFP4 需匹配指定硬件

模型权重：<https://huggingface.co/deep-principle/Hydrogen-1.0>

官方介绍：<https://blog.deepprinciple.com/introducing-hydrogen-1.0/>

**🖥️ 电脑操作与协同**

**★ Mage-VL-Cowork**

以统一策略结合图形界面和终端操作，执行电脑上的多步骤任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9267f45c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYwSU4icmLA4dICpBia6IYoGCOpAq4EN8IvLavWfvsrQTiaYN0z56ukOFdicItlDuZurrADYm8WJBic3dFWKJZ5ia4sYpWU52z93QcZc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

微软发布 Mage-VL-Cowork，将 GUI 操作与终端执行放在同一策略中处理，让模型可以根据任务选择操作界面或调用命令。官方标称模型规模为 4B，运行上下文为 32K。

**权重与评测代码采用 Apache 2.0 许可开放**，BF16 权重文件约 9.48 GB，这一大小并不等于运行所需显存。模型采用自定义 llava\_onevision2 架构，需要配套运行时与电脑执行环境，不能直接套用通用视觉模型的加载方式。

**上手门槛**

**自行部署**：🟡 中｜需配套自定义运行时｜需配置电脑执行环境

模型地址：<https://huggingface.co/microsoft/Mage-VL-Cowork>

**★ CoworkOS**

追踪长程任务、保留执行状态，让人与 Agent 围绕共享工件持续协作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=839a436d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbyHFMQn7wWwuw9p4oBJuAWiay0RxLtSTSeCbqfVQgWS0uVJ3FDaTMSe3WdqrwwPOgC2X9NICwic2ofW8ZLlQQqgXqW1run8uIKs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

RUC-NLPIR 开源的 CoworkOS 用 Main Agent 负责规划、分派和评估，由 Coordinator 追踪任务生命周期，并可按需加入子 Agent。Jobs 保存任务日志与状态，便于长程工作中断后继续推进。

项目文档展示了围绕 CAD、Blender 等共享工件开展协作并由人工审核的方式。它是需要外接模型服务的协同框架，不自带模型；源码采用 MIT 许可，桌面端面向 Apple Silicon Mac，命令行支持 macOS 与 Linux。

**上手门槛**

**开发接入**：🟢 较低｜通过 CLI 接入｜需配置外部模型服务

项目与安装说明：<https://github.com/RUC-NLPIR/CoworkOS>

**📄 文档解析**

**★ Xiaomi-OCR-0**

用 0.8B 模型解析文档，输出结构化内容、关键信息与文档问答结果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a50aadf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYBVVEztUldebsBhkibQYFSgPH8eUxKibxBKxsuD8W8PPYQImNAr8XCsnFapVZOlTBn3PCc1Us6dpDvKjEeY2K4eupwJBA9IWUQg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Xiaomi-OCR-0 已于 9 月 30 日发布，本期补收。这个 0.8B 模型覆盖文档解析、关键信息抽取与 OCRVQA：文档内容可转为 Markdown，关键信息可输出 JSON，公式以 LaTeX 表达。

**代码与权重采用 Apache 2.0 许可开放**。表格使用 OTSL 表达，可经后处理转为 HTML；既可整页解析，也可结合额外布局模型逐区域处理。区域解析需要增加布局组件，不能将其视为模型单独完成的默认能力。

**上手门槛**

**自行部署**：🟢 较低｜0.8B 权重已开放｜区域解析需额外布局模型

模型权重：<https://huggingface.co/xiaomi-research/Xiaomi-OCR-0>

项目地址：<https://github.com/xiaomi-research/Xiaomi-OCR-0>

**🎬 有声视频生成**

**★ MiniMax-H3 Turbo**

以 4、6 或 8 步生成有声视频，支持文本、首尾帧及参考素材控制。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca72195c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFban33Sv0iak1MEkc8Pgy2aWqaQx9vofxmWsQiayyMYcPqV0K4BppiaE2vyrrmQbDzY3hCgSHbL4wOWSF9JS99uLAdDX57g1oIb28%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Wuli 发布的 MiniMax-H3 Turbo 提供少步数视频生成适配，并配有 ComfyUI 节点与示例工作流。除文本与首尾帧输入外，8 步 Ref2VA 版本支持参考图像或视频，也可同时加入参考音频；音频不能作为独立的参考输入。参考能力已于 10 月 23 日更新。

不同版本需要搭配不同基座组件：4 步版本提供 LoRA 与融合输出投影，仍依赖官方 Transformer；6、8 步版本提供完整 Transformer，但仍需要官方文本编码器和 VAE。因此，下载 Turbo 权重并不意味着已经获得完整运行组件。

**权重采用 MiniMax H3 自定义社区许可**，使用时需遵守原模型许可条款。部署还需要相应 GPU 资源，具体配置应按所选版本和生成设置评估。

**上手门槛**

**自行部署**：🔴 高｜需加载 H3 基座组件与 Turbo 权重｜ComfyUI 节点要求 CUDA GPU

模型权重：<https://huggingface.co/Wuli-art/MiniMax-H3-Turbo>

ComfyUI 节点：<https://github.com/wuli-art/MiniMax-H3-Turbo-ComfyUI>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b2a41ba9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504019%26idx%3D1%26sn%3Da05b56376e52dfa306c75dc1fe279207)
