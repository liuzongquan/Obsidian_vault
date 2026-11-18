---
title: "AlignedHPO: Efficient Surrogate-Guided Loss Hyperparameter Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22658"
tags: ["AlignedHPO", "损失超参", "梯度对齐"]
---

# AlignedHPO: Efficient Surrogate-Guided Loss Hyperparameter Optimization

提出AlignedHPO，用Jacobian向量积与可微指标代理调优可微损失超参，并加归一化对齐与梯度平滑，超梯度计算比隐式微分快近12倍。

[阅读原文](https://arxiv.org/abs/2611.22658)

## 内容

arXiv:2611.22658v1 Announce Type: cross
Abstract: Modern deep learning losses involve multiple hyperparameters, such as weights, scales, and margins, typically tuned manually or through expensive black-box optimization despite their differentiability. We propose AlignedHPO, an efficient framework for tuning differentiable loss hyperparameters using gradient alignment and surrogate validation objectives. Our method employs Jacobian-vector products to reduce hypergradient computation time and memory, while differentiable metric surrogates guide optimization toward task-specific evaluation criteria. We address gradient magnitude ambiguity and stochastic instability through normalized alignment and gradient smoothing. Experiments with generalized Focal Loss and ArcFace demonstrate effective adaptation across long-tailed classification and open-set face recognition. AlignedHPO achieves competitive or improved performance compared to implicit differentiation, with nearly 12x faster hypergradient computation. These results highlight the potential of efficient surrogate-guided loss hyperparameter optimization.
