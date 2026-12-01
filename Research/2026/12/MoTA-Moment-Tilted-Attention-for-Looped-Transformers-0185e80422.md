---
title: "MoTA: Moment-Tilted Attention for Looped Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39477"
tags: ["MoTA", "循环Transformer", "矩倾斜注意力"]
---

# MoTA: Moment-Tilted Attention for Looped Transformers

提出矩倾斜注意力MoTA，用同一注意力权重检索内容并为下一轮写入目标，四个模型规模上预训练表现均提升。

[阅读原文](https://arxiv.org/abs/2611.39477)

## 内容

arXiv:2611.39477v1 Announce Type: new
Abstract: Looped Transformers increase the computational depth of language models by repeatedly applying shared layers. However, standard looped Transformers rely on hidden-state updates to guide subsequent attention reads, leaving the next retrieval goal implicit. In this paper, we introduce Moment-Tilted Attention (MoTA), which uses the same attention weights to retrieve content and write a compact target for the next loop. To guide the next read, MoTA uses soft moment matching to move the attention-weighted mean of learned source features toward the target while preserving proximity to the original attention distribution. The resulting update uses source covariance to determine the correction direction and the range of projected source scores to set a closed-form step size. We further establish a descent guarantee for the dual objective. Experiments across four model sizes demonstrate consistent improvements in aggregate pretraining performance over standard looped Transformers. The gains extend to mathematical knowledge after lightweight adaptation, with further improvements in mathematical problem solving, scientific question answering, and analytical reasoning at larger model scales after mathematical midtraining.
