---
title: "Spherical Physics-informed Neural Operator with Multi-scale Coupling for Meteorological Downscaling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24708"
tags: ["球面神经算子", "气象降尺度", "物理约束"]
---

# Spherical Physics-informed Neural Operator with Multi-scale Coupling for Meteorological Downscaling

提出球面物理信息神经算子，通过球面拉普拉斯分解与多尺度耦合改进气象降尺度。

[阅读原文](https://arxiv.org/abs/2610.24708)

## 内容

arXiv:2610.24708v1 Announce Type: new
Abstract: Meteorological downscaling is crucial for high-resolution regional climate forecasting and disaster early warning. While neural operators have emerged as a promising paradigm for modeling complex spatiotemporal mappings, existing frameworks often struggle with spherical manifold geometric distortions, inherent atmospheric multi-scale coupling mismatches, and lack of explicit atmospheric laws. We propose the Spherical Physics-informed Neural Operator, which utilizes a Spherical Laplacian Decomposition to partition atmospheric fields into hierarchical frequency components, maintaining exact point-wise correspondence across scales. To evaluate these representations at arbitrary locations, we introduce a localized spherical integral operator that approximates continuous kernel transforms via geometry-aware attention. Dynamical consistency is further enforced by embedding differentiable constraints into the learning process. Extensive experiments demonstrate that our framework attains superior accuracy and zero-shot generalization across various meteorological variables and unseen queries, representing a robust and interpretable solution for global-to-regional meteorological downscaling.
