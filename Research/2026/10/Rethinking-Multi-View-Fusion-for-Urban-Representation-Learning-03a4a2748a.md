---
title: "Rethinking Multi-View Fusion for Urban Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-29T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31850"
tags: ["PRISM", "MoE路由", "城市表征"]
---

# Rethinking Multi-View Fusion for Urban Representation Learning

论文提出 PRISM 框架，用稀疏 MoE 路由与 PID 式调节缓解多视图城市表征中的梯度冲突。

[阅读原文](https://arxiv.org/abs/2610.31850)

## 内容

arXiv:2610.31850v2 Announce Type: replace-cross
Abstract: Urban region representation learning encodes heterogeneous urban signals, such as mobility flows, points of interest, and land-use patterns, into unified embeddings for downstream tasks, including check-in prediction, crime forecasting, and service demand estimation. Existing approaches rely on globally shared fusion and joint optimization, implicitly assuming uniform modality importance and naturally balanced multi-objective training. However, urban data is inherently heterogeneous. Our empirical analysis reveals two structural issues: (i) modality utility varies markedly across regions, causing static fusion to overemphasize signals from certain modalities; and (ii) heterogeneous objectives exhibit persistent gradient imbalance, causing representational bias and unstable training. We present PRISM, a self-adjusting framework for adaptive multi-view learning. PRISM adapts sparse Mixture-of-Experts (MoE) routing to learn region-specific view allocations, while a Proportional-Integral-Derivative (PID)-inspired regulation mechanism mitigates gradient conflicts during optimization. Experiments on three large-scale urban datasets show that PRISM achieves more competitive performance than strong multi-view baselines, while providing more stable optimization behavior and more balanced region representations.
