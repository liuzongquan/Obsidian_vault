---
title: "Agent学习新范式：人大AEWM给智能体直接纠偏"
source: "PaperAgent"
category: "综合"
score: 82
published: "2026-10-13T11:28:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512645&idx=2&sn=e4e83502e36fd316550417cc1ec702a1"
tags: ["AEWM", "Action Judge", "长任务纠偏"]
---

# Agent学习新范式：人大AEWM给智能体直接纠偏

人大提出AEWM世界模型，通过Action Judge与State Revision改写噪声决策，判断macro-F1达70.5%，代码已开源。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512645&idx=2&sn=e4e83502e36fd316550417cc1ec702a1)

## 内容

PaperAgent 2026-10-13 11:28 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=108c1597&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwC4cwOEEYu4ticy6nrNIc1mbSvHHZicc8uD6iboCdysiaEBaWzJMo3NXpKBhRzOw2heHE6g2z47ibjV64lib6EWotsb7pbPxgvAKFp2Y%2F0%3Fwx_fmt%3Djpeg)

工具反馈明明是真的，Agent 为什么还是会越做越偏？

中国人民大学提出 **AEWM**：把世界模型的关注点，从“环境会返回什么”，转向“这一步会把任务带向哪里”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0faebdbe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDgJhoKHhqx3GwXLBMavdL4Df0Ql1P39icmEZa9eMLE7aXsaxovZvggBcQldQJsS6qsf7mVtt37TXv2HYPEh9rWgENKNuUeGhAA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**长任务的痛点：错误会留在历史里**

长任务中，语言世界模型模拟搜索结果、终端输出、测试反馈等价值有限；更糟的是错误留在历史里，形成任务状态污染，持续误导决策。AEWM 专门修正这一点。

*代码已开源*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e39e0ed5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAVKplEuKArZ8yX1u49DN5OWjb6iatPJSliazPFUKSHjlhuk5guiaD9oYoKygamfOZJkqf1CgKxDuI1xQ5YFuiaDPdU1MLtZlT7cicA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## EditAct：先判断，再改写，最后真执行

**（1）判断。** Action Judge 在执行前，只看已有历史和当前提议，区分关键推进（critical）、有效探索（exploratory）与噪声决策（noisy）。

**（2）改写。** 仅对 noisy 调用 State Revision，同时替换当前推理与行动；保留此前历史，不编造工具反馈。

**（3）执行。** 真实工具执行保留或修改后的行动，新推理、行动和实际反馈一起进入后续历史。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9ab2d00&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCXctgrH0icyKkYL8WankDicEdIJKWiareQO6dZS2ceTJvWFcmTnoTWS3gJGdOJ9KMGtibibMxLF3WbibTvupC8OWdsXfW9m5T22NtLU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*判断与修订的训练，以及 EditAct、AEWM-RFT 的衔接（论文图2）*

这里有个重要区别：**没直接解题，不等于无用。** 能排除合理分支、降低不确定性的探索仍会保留。AEWM 也不只是给一句建议，而是直接改写下一步。

## 纠偏能力，是怎么学出来的？

AEWM 基于 Qwen3.5-35B-A3B，在搜索、终端和软件工程三个领域统一训练：先用 **52.16B tokens** 做 mid-training，再用 **12万条**高质量样本 SFT，判断与修订各占一半。

判断标签来自完整轨迹的回溯标注，但模型输入不包含未来信息；修订样本则要求实际执行后，确实带来任务进展。

## 实验：能判断，也能把任务做得更好

在含 3,000 条决策的 Action Judge 基准上，AEWM 的 macro-F1 达到 \*\*70.5%\*\*，超过最强对照 **10.6个百分点**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ae41ed8b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBcGBzKMhJyIFtYmuPiaibL2tJFibcx7woOkQhwEkDTxUHuj8MRLTibrwOdv6iaiaOkeKkQMSFyphrPdvicr7VEuv2NHYwo5y2H1LBhV4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*三个领域及整体的动作判断表现（论文图3）*

接入 EditAct 后，4B、9B、35B-A3B 三个 Agent 的六项基准平均分，分别比最强基线高 **6.7、5.2、3.2分**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b803df8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwATmkVepmT7Y3KM2gX8pzLibMwWU2OG7gWtP3jo9y8J8GrCe51T69cXxcdDJibwNj4xViaGO9RibMNW00ZMRGQGvntBAFrMzOzvGjE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*35B-A3B：ReAct 与 EditAct 对比（论文图1局部，分行排版；纵轴范围不同）*

以 35B-A3B 为例，相对 ReAct，BrowseComp **40.9→48.1**，Terminal-Bench 2.0 **37.1→48.3**。这些是接入独立 AEWM 后的系统增益，在线判断与修订需要额外模型调用。

## 深入分析：提醒，不如直接改

消融中，直接编辑优于“判错后让 Agent 重采样”和“只给推理提示”；只改推理或只改行动，也都不如一起改。

一个终端案例很直观：Agent 在 IPv4 列表里没看到服务端口，便怀疑启动失败。AEWM 将检查转向 IPv6，后续再用真实 RPC 验证功能。**问题不在服务没启动，而在检查方式漏掉了信息。**

搜索行为也发生变化：最长连续搜索序列的均值 **16.9→13.2**，每题访问的不同网页数 **7.7→10.1**。表现为更少连续搜索、更多页面阅读，而非只是反复换关键词。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89c51359&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCx4DyKzs53Wp9Ox5YlgXfibpeOu4zH4JNvX6Rlh8ibd8rwk1SZEia603qTN7ypNjBUEPib3uCHIiciaV6YUSxPoOiaNicyQYSZLDOz86A%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*搜索行为对比（论文图5）*

## 把外部纠偏，变成自己的能力

**AEWM-RFT（拒绝采样微调）** 用 EditAct 生成并经验证筛选的高质量轨迹，在各领域分别微调 Agent，测试时不再调用 AEWM。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5cd6dfcc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBcEddicnxiaVbD46L1Clvib9rWjlcae3NnDPdibJibWnoBQrAPLVBAK6piaWfDu4yzgPN6pUCHY0ktZfDdm8DR3PTER7n8OxLCfWBjw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*分数与平均交互轮数；测试时均不使用 AEWM（论文表2）*

相对 Self-RFT，三个领域的分数再提高 **2.2–2.6个百分点**。相对基础 Agent，BrowseComp、Terminal-Bench 2.0 的平均轮数分别下降 \*\*30.0%、16.7%\*\*；但 Doc2Repo 的轮数增加，并非所有任务都变短。

## 最后

AEWM 的启发是：**世界模型未必需要复刻环境，也可以学习决策如何影响任务进展，并在错误扩大前改写当前决策。**

让真实工具提供证据，让模型负责判断与纠偏。

```
论文： https://arxiv.org/abs/2609.28416  
代码： https://github.com/RUCAIBox/Agent-Editing-World-Model  
Hugging Face： https://huggingface.co/collections/RUC-AIBOX/agent-editing-world-model
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=fcdd1b5c&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512645%26idx%3D2%26sn%3De4e83502e36fd316550417cc1ec702a1)
