---
title: "Rethinking Multi-View Fusion for Urban Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31850"
tags: ["PRISM", "多视图融合", "城市表征"]
---

# Rethinking Multi-View Fusion for Urban Representation Learning

提出区域自适应稀疏MoE路由与PID式梯度调节，缓解城市多视图学习的模态效用差异与梯度失衡。

[阅读原文](https://arxiv.org/abs/2610.31850)

## 内容

arXiv:2610.31850v1 Announce Type: cross
Abstract: Urban region representation learning encodes heterogeneous urban signals, such as mobility flows, points of interest, and land-use patterns, into unified embeddings for downstream tasks, including check-in prediction, crime forecasting, and service demand estimation. Existing approaches rely on globally shared fusion and joint optimization, implicitly assuming uniform modality importance and naturally balanced multi-objective training. However, urban data is inherently heterogeneous. Our empirical analysis reveals two structural issues: (i) modality utility varies markedly across regions, causing static fusion to overemphasize signals from certain modalities; and (ii) heterogeneous objectives exhibit persistent gradient imbalance, causing representational bias and unstable training. We present PRISM, a self-adjusting framework for adaptive multi-view learning. PRISM adapts sparse MoE routing to learn region-specific view allocations, while a PID (Proportional Integral Derivative)-inspired regulation mechanism mitigates gradient conflicts during optimization. Experiments on three large-scale urban datasets show that PRISM achieves competitive performance compared with strong multi-view baselines, while providing more stable optimization behavior and more balanced region representations.
