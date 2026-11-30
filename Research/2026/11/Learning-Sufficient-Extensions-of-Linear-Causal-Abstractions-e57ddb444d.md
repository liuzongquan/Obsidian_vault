---
title: "Learning Sufficient Extensions of Linear Causal Abstractions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37190"
tags: ["因果抽象", "MiSE", "dataRSE"]
---

# Learning Sufficient Extensions of Linear Causal Abstractions

在仅知低层因果图与部分抽象变量时，提出最小充分扩展类与RSE/dataRSE算法恢复缺失抽象变量。

[阅读原文](https://arxiv.org/abs/2611.37190)

## 内容

arXiv:2611.37190v1 Announce Type: cross
Abstract: Causal abstraction summarizes complex low-level causal models into smaller and more interpretable abstract models. Learning abstractions from data usually requires substantial abstract-level knowledge, such as the abstract graph, high-level or interventional samples, or a complete map from low-level to abstract variables. We instead consider abstracting linear Additive Noise Models without high-level data, where only the low-level causal graph and a subset of the abstract variables are known. Since a consistent abstract model might not be causally sufficient even when the low-level model is, we introduce the class of minimal sufficient extensions (MiSE) of the initial abstract variables, which guarantee causal sufficiency without redundant variables. We then propose the Relevant Sufficiency Extender (RSE) algorithm, which provably enumerates exactly the MiSE. Its data-driven variant, dataRSE, uses low-level samples and the abstraction function of the initial variables to recover an extension with a consistent abstract model and the abstraction function of the new variables. We prove that at most one extension satisfies a non-collinearity condition on the abstract coefficients, and that dataRSE recovers it under exact regression. On synthetic abstractions satisfying this condition, dataRSE recovers the missing abstract variables and the abstraction function from finite samples, supporting abstract causal effect estimation.
