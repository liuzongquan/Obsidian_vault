---
title: "LOCU: Lowdin-Orthogonalized Constraint Updates for Multi-Constraint Policy Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26256"
tags: ["LOCU", "约束策略优化", "CMDP"]
---

# LOCU: Lowdin-Orthogonalized Constraint Updates for Multi-Constraint Policy Optimization

提出LOCU对奖励与约束自然梯度做Lowdin正交化，缓解多约束策略优化中的数值不稳定。

[阅读原文](https://arxiv.org/abs/2610.26256)

## 内容

arXiv:2610.26256v1 Announce Type: new
Abstract: We investigate multi-constraint policy optimization in constrained Markov decision processes (CMDPs), where interactions among constraint gradients often yield ill-conditioned update directions, causing numerically fragile steps and unintended cancellation or redundant overlap in constraint corrections. To address this, we propose LOCU, which mitigates numerical instability arising from constraint interactions by applying symmetric Lowdin orthogonalization to the natural gradients of the reward and constraints under the Fisher-Rao metric. Combined with Fisher-geometric screening and near-collinear compression, LOCU yields a compact reduced space in which the trust region becomes a Euclidean ball and constraints are handled symmetrically through a low-dimensional active-set solve. For infeasible iterates, LOCU constructs a Pareto-descent direction which preserves the local feasibility of satisfied constraints within the same reduced formulation. Experiments show that LOCU remains stable under high constraint coupling, narrow feasible regions, and infeasible starts, and generalizes across different cost critic architectures.
