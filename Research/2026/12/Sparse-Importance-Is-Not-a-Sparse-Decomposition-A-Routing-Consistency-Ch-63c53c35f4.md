---
title: "Sparse Importance Is Not a Sparse Decomposition: A Routing-Consistency Check for Parameter Decomposition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00458"
tags: ["参数分解", "路由一致性", "SPD"]
---

# Sparse Importance Is Not a Sparse Decomposition: A Routing-Consistency Check for Parameter Decomposition

提出重要性-路由一致性检查，指出稀疏重要性不必然意味着参数分解稀疏，并在玩具模型验证。

[阅读原文](https://arxiv.org/abs/2612.00458)

## 内容

arXiv:2612.00458v1 Announce Type: cross
Abstract: Parameter decomposition methods aim to express a trained network as a sum of subcomponents, each corresponding to a distinct mechanism. Stochastic Parameter Decomposition (SPD) learns a causal importance function over rank-one subcomponents, and the sparsity of that assignment is read as evidence that a mechanism has been isolated. This evidence is never checked against the parameters it describes. We introduce an importance--routing consistency check, which tests an importance assignment against the learned weights by measuring what each subcomponent reads, writes, and routes into downstream subcomponents; the routing term needs only the weights and exposes cross-layer structure that SPD defers to post-hoc clustering. Alongside toy models, we evaluate it on the Toy Model of Geometry, a setting whose target function is determined by no one-dimensional projection of its inputs, so rank-one subcomponents are insufficient by construction. Across three importance functions, a relational Softmax--entropy variant produces near one-hot assignments over subcomponents remaining distributed across features: sparse importance does not entail a sparse decomposition, and only the check reveals it. Code: https://github.com/aisilab/spd-circuitry
