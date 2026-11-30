---
title: "On the Dissociation of Order and Identity in Number Manifold Representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36889"
tags: ["流形表示", "线性表征", "注意力模型"]
---

# On the Dissociation of Order and Identity in Number Manifold Representations

研究数字流形表示中顺序与身份信息的分离，提出顺序分量与读出分量分解并验证干预可分别调控两种运算。

[阅读原文](https://arxiv.org/abs/2611.36889)

## 内容

arXiv:2611.36889v1 Announce Type: cross
Abstract: Low-dimensional manifolds have been widely observed in neural network representations, even for ordered concepts such as numbers, whose values admit a natural linear ordering. Recent findings on the efficacy of manifold steering and geometric transformations in computation motivate a crystal-like perspective, wherein the manifold constitutes a coherent computational object whose geometry must be respected. However, established findings on the causal efficacy of linear representations challenge this perspective: why are interventions that disregard manifold geometry effective in certain cases? To reconcile these observations, we propose a clay-like perspective on manifold geometry, wherein distinct geometric components of a manifold serve different computational roles: a projection onto a line may support one operation, while the orthogonal component supports another. We demonstrate this in a minimal attention model trained to compute running maxima, a task comprising comparison and identity readout. We show that the norm-minimizing representation for comparison under prescribed margins is a positive rank-one ray, from which a bias-free linear decoder cannot recover multiple identities. We derive sufficient conditions for a functional decomposition into an ordered linear component (the order component) supporting comparison and its orthogonal complement (the readout component) supporting identity readout. The trained model consistently realizes this decomposition, and interventions on the two components selectively steer the corresponding operations. Our findings reconcile the computational utility of linear representations with nonlinear manifold geometry for ordered concepts. More broadly, understanding how models compute with manifolds requires more than characterizing their geometry: it requires identifying the computational roles of their geometric components.
