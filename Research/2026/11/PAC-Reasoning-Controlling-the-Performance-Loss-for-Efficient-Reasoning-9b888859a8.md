---
title: "PAC Reasoning: Controlling the Performance Loss for Efficient Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.09133"
tags: ["PAC Reasoning", "推理效率", "think/非think切换"]
---

# PAC Reasoning: Controlling the Performance Loss for Efficient Reasoning

提出PAC Reasoning，用性能损失上置信界确定thinking与非thinking模式切换阈值，实现无分布假设的损失可控。

[阅读原文](https://arxiv.org/abs/2510.09133)

## 内容

arXiv:2510.09133v4 Announce Type: replace
Abstract: Large reasoning models (LRMs) have achieved remarkable progress in complex problem-solving tasks. Despite this success, LRMs typically suffer from high computational costs during deployment, highlighting a need for efficient inference. A practical direction is to switch the LRM between thinking and non-thinking modes dynamically. However, such approaches often introduce additional reasoning errors and lack statistical guarantees for the performance loss, which are critical for high-stakes applications. In this work, we propose Probably Approximately Correct (PAC) Reasoning that controls the performance loss under the user-specified tolerance. Specifically, we construct an upper confidence bound on the performance loss and determine a threshold for switching to the non-thinking model. Theoretically, using the threshold to switch between the thinking and non-thinking modes ensures bounded performance loss in a distribution-free manner. Our experiments on reasoning benchmarks show that the proposed method can save computational budgets and control the user-specified performance loss.
