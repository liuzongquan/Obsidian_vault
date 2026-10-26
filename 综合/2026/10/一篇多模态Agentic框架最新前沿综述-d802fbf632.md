---
title: "一篇多模态Agentic框架最新前沿综述"
source: "PaperAgent"
category: "综合"
score: 78
published: "2026-10-26T11:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513014&idx=1&sn=b2768db5e1d492e4b51d5c429691122a"
tags: ["多模态Agent", "综述", "感知融合"]
---

# 一篇多模态Agentic框架最新前沿综述

解读马里兰大学等机构60页综述，以模态为中心梳理多模态Agent的感知、编排、记忆与行动模块。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513014&idx=1&sn=b2768db5e1d492e4b51d5c429691122a)

## 内容

PaperAgent 2026-10-26 11:03 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=307717ef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCFAkFD4JYlflE9KRjV4bvYNRicR3QQhhhN0H7lrico7kibsKrZdwhPRcX8bkdWUekxVOVNIsr9Mg4V4RSBLO8Jx6ZeAxINmtjuRQ%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

LLM 带火了 **Agent**，但当 Agent 开始看图、听声、看视频时，整个架构该怎么变？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d17a8f0a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwC81Q2zS8TyboB4xhGvCr7yHOIeDNicLgZ6Rx0jO2cfSicSR7y1RK2OutNQgtlVs5sTxtOW371vyprRqREDSmnOTG5ZuF475c4EM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

马里兰大学、牛津、KAUST、NUS这篇 60 页综述首次以**模态为中心**的视角，系统梳理了多模态如何重塑 Agentic 框架的每一个模块——感知、推理、规划、记忆与行动。Agent记忆的尽头竟然还是RAG

![图4：Agentic 框架演进图](https://wechat2rss.bestblogs.dev/img-proxy/?k=d92ebb50&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDtKZhxocLmB4xekowsUw2I71zwtkiaibnzWwVs34V36oL1Ipe6WZr9GJ7KOblibybCibZnmVlaQzSQTAY43EiaFwibbDPrxib1GnMT3o%2F640%3Fwx_fmt%3Djpeg)

图4：Agentic 框架演进图

从 2021 年 WebGPT 起步，到 2025 年 early-fusion 一统江湖的趋势，演进路线一目了然：

## 认知闭环：Agent 的三件套

把现代 Agentic 框架抽象为一个仿生认知闭环：**感知（Perception）→ 编排器（Orchestrator）→ 行动（Action）**。

![图1：Agentic 总体架构](https://wechat2rss.bestblogs.dev/img-proxy/?k=46154034&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB7bOO8RckDOS97QAfPfGsTAkVOYx5wIhemgLDBBNZfE3wVxcxKMKZMURK2wdOH2EF7ly6SvMEXvnibxwlwnfMHwXYXbjB8aFoQ%2F640%3Fwx_fmt%3Djpeg)

图1：Agentic 总体架构

* 感知模块负责把原始多模态输入”翻译”为可推理的表征；
* 编排器是”大脑”，承担推理、规划与记忆管理（工作记忆、情景记忆、语义记忆三层）；
* 行动模块通过工具调用、GUI 操作或物理执行与环境交互，并把结果写回记忆。

## 感知融合的三代范式

按多模态信息如何进入大脑划分出三代感知策略：

![图2：三种感知融合方式](https://wechat2rss.bestblogs.dev/img-proxy/?k=94feef07&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBiaGQzMOibibTfGoYYU8xjldMJYFWD91yOURF6lhbfOk0Uw9aRlCAgk6KAe2uHgicZqUdXy70JcEibnZZ8hKZX2DsUOsOtUtSyRAWg%2F640%3Fwx_fmt%3Djpeg)

图2：三种感知融合方式

1. **委托式（Delegated）**：纯文本 LLM 当指挥官，调用 CLIP、SAM、Whisper 等外部工具，把图像/音频转成文字再理解。模块化强，但”看图说话”必然丢失信息；
2. **晚期融合（Late-fusion）**：用冻结的模态编码器 + 投影层，把视觉 token 注入 LLM 嵌入空间（LLaVA、Flamingo 路线），轻量、可本地部署；

   ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b10925a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwAcFH7SHb1oJC4EcGIqkQoLrXvCHuXy5VCXA7NJLhMU3MibPCtLVhgpo7FNtd9EJGM0bEib76g0jfvzrkyMjMibfDqBI2cib9ELBhM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
3. **早期融合（Early-fusion）**：GPT-4o、Gemini 这类原生多模态模型，所有模态统一分词、共享注意力，跨模态理解最深，但推理成本高。

**融合多模态信息的框架，普遍优于以语言为中间表示的框架**——文字转译是有损压缩。

## 多模态重塑五大模块

以此为轴，展开了一套模态中心的分类法：

* **推理规划**：从纯语言的 CoT/ReAct，到视觉锚定推理（Set-of-Marks、坐标定位），再到 ImageBind 式的跨模态联想；
* **记忆**：从”各模态分库存、文本做索引”，走向统一嵌入空间的跨模态检索（如 HM-RAG）；同时必须处理上下文爆炸——VideoAgent 用稀疏检索把每查询帧数压到 8.4 帧，处理量降低 20 倍；

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7eb9b0d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwD7odR6tWiaBeomzDN24F7HvLu80VEbzUpSh4IDUbbErF7630DOcuanAsHJD1tSLkgZHfDtXHFJZ9sDs2AoTDMcHekn9wHJIyyk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

* **行动空间**：从 JSON/API 调用，扩展到像素级点击（GUI Agent）与连续电机控制（VLA 模型如 RT-2、OpenVLA）。

![表1：各应用领域的评估方法汇总](https://wechat2rss.bestblogs.dev/img-proxy/?k=72ec4e22&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAEy0yxKvss63ObxnaaoibPzIBj6tzporBnDHviaiaDRNKDv5jMLzCcHTKp3aqCLxNtcY9dGYVTX6vc8Z4U2GR82eMARWuVmIAsko%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表1：各应用领域的评估方法汇总

评估方式上有个反直觉发现：\*\*LLM-as-a-Judge 只占约 5%\*\*，且仅限于 GUI/Web 领域；机器人和视频理解几乎全部依赖任务成功率等确定性指标。

## 四、四大应用版图

论文将代表性框架归入四大战场：

![图3：应用领域分类](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1d9dc9c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBkw2u1lWLwiatpIvwbhVykEMnOl3AKbFnRibarayVnq3aD1gaNHrzIqiar7XUBlnjmicPOutO2ptZQwmH2w6wrek3eTqzEslAhAxs%2F640%3Fwx_fmt%3Djpeg)

图3：应用领域分类

* **机器人与具身智能**：从 SayCan 的”语义+物理可行性”双重打分，到端到端 VLA（RT-2、OpenVLA、π0.5、GR00T N1）直接输出动作 token；
* **GUI 与网页导航**：SeeAct、WebVoyager 靠视觉定位操作界面，但与人类仍有 **60–70% 的差距**（WebArena 等基准）；
* **多媒体内容生成与编辑**：GenArtist、AudioGPT 等编排生成工具链；
* **长视频理解与检索**：VLog、VideoMind 等解决小时级视频的时序推理。

![表2：机器人与具身智能框架对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=2a93d16a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCAHhYdiaU4tTAB9JMQv7CKq7bxGy9PS3BXwAUGu9JSEtgye4njYoNwvvtLGO2m75CCF6JOqQ6ne4JBswTqNhrmB5utggrhO8gM%2F640%3Fwx_fmt%3Djpeg)

表2：机器人与具身智能框架对比

机器人领域的框架对比尤其能说明问题——可以清楚看到骨干模型、训练策略与融合方式的三代演进

## 结语

这篇综述的价值不在于罗列了多少模型，而在于提供了一把”模态标尺”：下次看到一个新 Agent 框架，先问三个问题——**感知怎么融合？记忆怎么存？行动怎么接地？** 答案基本就决定了它的能力上限与部署成本。

```
A Survey on Foundations and Frontiers of Multimodal Agentic Frameworks: Techniques and Applications  
https://arxiv.org/pdf/2608.20379
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4a4464e9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513014%26idx%3D1%26sn%3Db2768db5e1d492e4b51d5c429691122a)
