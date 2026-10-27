---
title: "What Makes Synthetic Hard Negatives Work in Vision-Language Pretraining?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.09700"
tags: ["SNAP", "合成难负例", "视觉语言预训练"]
---

# What Makes Synthetic Hard Negatives Work in Vision-Language Pretraining?

分析合成难负例迁移到视觉语言预训练的两种失败模式并提出SNAP，仅增不到10%训练开销即在CLIP/FLIP上稳定提升。

[阅读原文](https://arxiv.org/abs/2610.09700)

## 内容

arXiv:2610.09700v2 Announce Type: replace
Abstract: Synthetic hard negatives generated in the representation space have proven effective for unimodal self-supervised learning, but transferring this idea to vision-language pretraining is not straightforward. We analyze six representation-space synthesis strategies and identify two failure modes in their transfer to vision-language pretraining: cross-modal constructions that produce overly easy negatives or pull them toward the query, and intra-modal constructions that incorporate the matched positive. We also observe logit-scale saturation when training with synthetic hard negatives and a learnable temperature, and find that fixing the temperature improves downstream performance. Using this geometric analysis we propose SNAP, which generates intra-modal hard negatives that never involve the positive from either modality, avoiding both failure modes entirely. SNAP is model-agnostic, requires no external generative models, and adds less than 10% training time overhead. Evaluated on top of CLIP and FLIP across multiple architectures and datasets, SNAP delivers consistent improvements on zero-shot retrieval, zero-shot classification, and linear probe evaluation.
