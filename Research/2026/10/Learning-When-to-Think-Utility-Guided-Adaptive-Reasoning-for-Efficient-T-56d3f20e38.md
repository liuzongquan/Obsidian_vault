---
title: "Learning When to Think: Utility-Guided Adaptive Reasoning for Efficient Text Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21030"
tags: ["AURA", "自适应推理", "文本检索"]
---

# Learning When to Think: Utility-Guided Adaptive Reasoning for Efficient Text Retrieval

提出AURA按中间推理状态区分相关文档的能力进行监督，并训练效用估计器自适应停止推理，延迟从4.6秒降至0.76秒。

[阅读原文](https://arxiv.org/abs/2610.21030)

## 内容

arXiv:2610.21030v1 Announce Type: cross
Abstract: Reasoning-conditioned embeddings can improve retrieval by progressively refining semantic constraints. However, additional reasoning may introduce over-generalized or semantically noisy abstractions that weaken retrieval specificity. Existing methods largely supervise reasoning through final retrieval outcomes, providing limited guidance over the refinement process itself. We propose AURA, a framework that directly supervises intermediate reasoning states according to how well they separate relevant documents from hard distractors. AURA further trains a lightweight utility estimator over prefix-conditioned embeddings to adapt reasoning depth at inference time. On the reasoning-intensive BRIGHT benchmark, AURA-4B achieves 34.7 average nDCG@10 while using 2.8 reasoning steps and 96 generated tokens per query. Under matched deployment conditions, adaptive stopping reduces latency from 4.6 to 0.76 seconds relative to full-trajectory reasoning. Results on MS MARCO further suggest that this specialization need not substantially degrade conventional in-domain retrieval.
