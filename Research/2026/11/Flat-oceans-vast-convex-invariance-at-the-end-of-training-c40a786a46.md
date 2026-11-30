---
title: "Flat oceans: vast convex invariance at the end of training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35280"
tags: ["平坦性", "凸不变性", "参数空间"]
---

# Flat oceans: vast convex invariance at the end of training

发现训练末期参数空间存在大范围凸不变区域，网络输出在采样方向上近似不变。

[阅读原文](https://arxiv.org/abs/2611.35280)

## 内容

arXiv:2611.35280v1 Announce Type: cross
Abstract: Flatness plays a central role in neural network optimization, Bayesian inference and generalization, yet commonly used characterizations are numerically delicate and limited to local approximations. We discover and characterize flat oceans: large, high-dimensional convex regions in parameter space within which a network's outputs on a given dataset remain exactly or approximately constant. Our analysis starts from an exact decomposition of the non-linear terms in the network response into a polynomial capturing cross-layer interactions and an activation-dependent residual. Differently from prior work, we approach the question of functional invariance constructively. We design procedures to describe flat oceans around any parameter which run in polynomial-time and use simple linear algebra. Our construction is precise and works across several architectures and activation functions. Experiments show that large invariant spaces emerge and persist during training, with sampled directions remaining approximately invariant far beyond generic parameter directions.
