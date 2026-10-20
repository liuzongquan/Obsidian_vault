---
title: "Muon Dynamics as a Spectral Wasserstein Flow"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.04891"
tags: ["Muon", "谱Wasserstein", "梯度流"]
---

# Muon Dynamics as a Spectral Wasserstein Flow

将Muon类归一化矩阵流表述为谱Wasserstein流，建立静态Kantorovich与梯度流解释。

[阅读原文](https://arxiv.org/abs/2604.04891)

## 内容

arXiv:2604.04891v3 Announce Type: replace-cross
Abstract: Gradient normalization can stabilize deep-learning optimization, and spectral normalizations are especially natural for matrix-shaped parameter blocks; Muon is the motivating example. We study an idealized deterministic, continuous-time, vanishing-momentum version of this idea in the mean-field regime, where wide models are represented by probability measures on parameter space. Starting from normalized matrix flows, we introduce Spectral Wasserstein distances indexed by norms $\gamma$ on positive semidefinite matrices: the trace norm recovers the classical $W\_2$ distance, the operator norm gives the Muon geometry, and Schatten norms interpolate between them. We develop a static Kantorovich formulation, a max--min robust-cost representation, and Gaussian reductions extending the Bures formula. For monotone norms, we prove equivalence with a Benamou--Brenier formulation and obtain a gradient-flow interpretation of normalized mean-field training dynamics. Numerical experiments illustrate the resulting flows for MMD objectives, Gaussian reductions, two-layer ReLU models, and shallow attention.
