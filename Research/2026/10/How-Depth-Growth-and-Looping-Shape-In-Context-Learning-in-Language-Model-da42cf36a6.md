---
title: "How Depth Growth and Looping Shape In-Context Learning in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31421"
tags: ["深度增长", "循环模型", "上下文学习"]
---

# How Depth Growth and Looping Shape In-Context Learning in Language Models

在最高3B参数模型与受控任务上发现深度增长与循环复用带来更强的上下文学习归纳偏置，并传播早期归纳头。

[阅读原文](https://arxiv.org/abs/2610.31421)

## 内容

arXiv:2610.31421v1 Announce Type: cross
Abstract: Looped and depth-grown language models reuse computations across depth and have attracted interest for their reasoning capabilities. Building on prior suggestive evidence of improved in-context-learning (ICL), we investigate how such reuse favors ICL, including how it shapes the acquisition, retention, and mechanisms of this ability. Our analysis spans pretrained language models up to 3B parameters and controlled tasks. The experiments provide evidence for a shared inductive bias toward learning from context: grown and looped models rely more on information in context and, compared with a full-depth dense reference, acquire ICL earlier in controlled tasks and retain it more strongly when learning fixed associations in the weights is also possible. Tracing attention heads through training reveals that depth growth propagates early induction heads across layers. Ablations show that grown and looped models rely more strongly on induction-ranked heads for both few-shot performance and later-token prediction. Together, these findings provide evidence for a shared inductive bias toward learning from context and suggest that (soft) parameter reuse shapes how this ability develops and which attention mechanisms support it.
