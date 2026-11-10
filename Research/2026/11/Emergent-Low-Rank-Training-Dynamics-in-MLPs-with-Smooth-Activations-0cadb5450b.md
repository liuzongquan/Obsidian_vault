---
title: "Emergent Low-Rank Training Dynamics in MLPs with Smooth Activations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.06208"
tags: ["低秩训练", "MLP", "梯度下降"]
---

# Emergent Low-Rank Training Dynamics in MLPs with Smooth Activations

分析平滑激活MLP在梯度下降下的权重动力学，刻画训练集中于不变低维子空间。

[阅读原文](https://arxiv.org/abs/2602.06208)

## 内容

arXiv:2602.06208v2 Announce Type: replace-cross
Abstract: Recent empirical evidence has demonstrated that the training dynamics of large-scale deep neural networks occur within low-dimensional subspaces. While this has inspired new research into low-rank training, compression, and adaptation, theoretical justification for these dynamics in nonlinear networks remains limited. %compared to deep linear settings. To address this gap, this paper analyzes the learning dynamics of multi-layer perceptrons (MLPs) under gradient descent (GD). We demonstrate that the weight dynamics concentrate within invariant low-dimensional subspaces throughout training. Theoretically, we precisely characterize these invariant subspaces for two-layer networks with smooth nonlinear activations, providing insight into their emergence. Experimentally, we validate that this phenomenon extends beyond our theoretical assumptions. Leveraging these insights, we empirically show there exists a low-rank MLP parameterization that, when initialized within the appropriate subspaces, matches the classification performance of fully-parameterized counterparts on a variety of classification tasks.
