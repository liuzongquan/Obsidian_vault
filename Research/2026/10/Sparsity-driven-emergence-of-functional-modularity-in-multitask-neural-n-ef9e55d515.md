---
title: "Sparsity-driven emergence of functional modularity in multitask neural networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32153"
tags: ["功能模块化", "稀疏正则", "多任务网络"]
---

# Sparsity-driven emergence of functional modularity in multitask neural networks

发现稀疏正则可在多任务网络中催生任务选择性功能token，深度层特化、浅层保留共享计算。

[阅读原文](https://arxiv.org/abs/2610.32153)

## 内容

arXiv:2610.32153v1 Announce Type: cross
Abstract: Neural networks can learn multiple tasks, but how learning organizes shared computation into specialized and reusable components remains poorly understood. In this work, we show that sparsity inducing regularization promotes functional modularity in multitask networks without predefined module boundaries. Using functional profiling in multilayer perceptrons and a lightweight transformer, we identified compact, task-selective subnetworks, termed functional tokens. Across rule-based task families, selectively retaining these tokens preserves their associated functions while reducing performance on other tasks. Such specialization develops preferentially in deeper layers during training, while earlier layers retain shared computation. Regularization strength and form shape module compactness and specialization, while task weighting alters functional allocation. Moreover, extracted functional tokens can be recombined through alternative pathways to reconstruct a learned composite computation without retraining, preserving their connectivity and learned weights. Our results suggest that sparsity-constrained optimization shapes not only parameter use but also the organization and reuse of learned computation.
