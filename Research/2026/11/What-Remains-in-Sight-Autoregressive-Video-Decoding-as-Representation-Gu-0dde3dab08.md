---
title: "What Remains in Sight? Autoregressive Video Decoding as Representation-Guided Context Rewriting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04164"
tags: ["ReCR", "自回归视频", "上下文重写"]
---

# What Remains in Sight? Autoregressive Video Decoding as Representation-Guided Context Rewriting

提出免训练方法ReCR，用解码器内部表征选择可见历史并映射到紧凑因果轴，提升长视频生成稳定性。

[阅读原文](https://arxiv.org/abs/2611.04164)

## 内容

arXiv:2611.04164v1 Announce Type: cross
Abstract: Long-horizon video generation is increasingly moving toward autoregressive rollout, where each newly generated segment becomes part of the evidence used for future prediction. Recent causal decoders, long-context training, and KV-cache mechanisms have extended feasible duration, but most inference pipelines still decide the visible past implicitly through recent windows, compressed caches, or external memory. This raises a direct question: \textbf{can the choice of which past frames or segments to show to the decoder be treated as an explicit test-time decision?} We answer this question with \textsc{ReCR}, a training-free method that formulates autoregressive video decoding as representation-guided context rewriting. At each step, \textsc{ReCR} builds a selected visible context from the generated history by using internal decoder representations to favor context units that match the global rollout state, avoid redundancy with the recent continuation, preserve temporal boundary coverage, and widen the range of spatial layouts in view. The selected units are then mapped onto a compact causal axis before decoding the next block. Across long-horizon text-to-video benchmarks, \textsc{ReCR} consistently improves multiple autoregressive backbones under matched visible-token budgets. Empirical analyses such as representation-space diagnostics and transition-count prompt switching further show that improving what remains visible is an effective path toward more stable long-video decoding.
