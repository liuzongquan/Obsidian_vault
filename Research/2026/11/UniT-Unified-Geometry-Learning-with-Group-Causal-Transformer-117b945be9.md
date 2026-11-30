---
title: "UniT: Unified Geometry Learning with Group Causal Transformer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.21131"
tags: ["UniT", "统一几何学习", "在线重建"]
---

# UniT: Unified Geometry Learning with Group Causal Transformer

提出组因果Transformer UniT，以next-group-prediction统一在线感知与离线重建，在十一基准达SOTA。

[阅读原文](https://arxiv.org/abs/2605.21131)

## 内容

arXiv:2605.21131v2 Announce Type: replace
Abstract: Recent feed-forward geometry perception models have made substantial progress in inferring dense 3D structure from sensor observations. However, this progress has largely been driven by task-specific designs, leaving essential capabilities such as online perception, offline reconstruction, long-horizon scalability, multi-modal integration, and metric-scale estimation fragmented across multiple incompatible paradigms. We present UniT, a novel Group Causal Transformer that unifies these seemingly disparate capabilities within a single formulation to enable unified geometry learning. Our first insight is to formulate geometry learning as "next-group-prediction", allowing the same model to operate online through successive steps over single-frame groups or offline by processing a multi-frame group in a single step. To make this formulation scalable over long horizons and effective for metric-scale generalization, we further develop queue-style KV caching and a scale-adaptive geometry loss, respectively. The former leverages anchor-free relational modeling to reduce long-range dependencies on early frames, allowing outdated cached states to be safely discarded for bounded memory usage. The latter factorizes the metric-scale assumption into scale-invariant constraints and a partial metric-scale term, implicitly encouraging a progressive transition from learning easier scale-invariant geometry to recovering more challenging metric scale. Together with a plug-in modal attention module for auxiliary modalities, UniT achieves state-of-the-art performance in unified geometry perception, as validated on eleven benchmarks spanning seven representative tasks against nine strong baselines.
