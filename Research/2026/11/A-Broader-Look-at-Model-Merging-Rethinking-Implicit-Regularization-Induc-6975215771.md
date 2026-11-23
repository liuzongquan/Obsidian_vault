---
title: "A Broader Look at Model Merging: Rethinking Implicit Regularization Induced by Task Arithmetic"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.07990"
tags: ["模型合并", "隐式正则", "任务算术"]
---

# A Broader Look at Model Merging: Rethinking Implicit Regularization Induced by Task Arithmetic

发现任务算术系数搜索带来隐式正则，实证去除该正则在多架构多领域显著提升模型合并性能，并讨论正则强度与泛化。

[阅读原文](https://arxiv.org/abs/2610.07990)

## 内容

arXiv:2610.07990v2 Announce Type: replace-cross
Abstract: Model merging aims to build a multi-task model cheaply by combining the weights of individual task-specific models. To perform well across multiple tasks, most existing merging methods use an additional dataset to find the coefficients for the best linear combination of task-specific weight updates. However, we identify an implicit regularization in this standard practice: searching over coefficients restricts the candidate models to a subspace spanned by task-specific weight updates. In this work, we investigate whether this regularization is actually useful. Surprisingly, empirical results show that in existing benchmarks, optimizing merged-model weights without this regularization significantly boosts the performance of common merging methods across multiple architectures and domains, even in an extremely data-limited scenario where only one instance is available per class. We further investigate strategies for using the additional dataset in different settings and discuss their practical use. We show that generalization is a key factor when choosing the regularization strength. Overall, this work calls for revisiting the existing model-merging pipeline, motivating a broader exploration of the weight space and a reconsideration of the implicit regularization induced by task arithmetic.
