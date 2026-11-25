---
title: "Local Policy Manifolds for Efficient Multi-Objective Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.04022"
tags: ["LLE-MORL", "多目标RL", "策略流形"]
---

# Local Policy Manifolds for Efficient Multi-Objective Reinforcement Learning

提出LLE-MORL利用策略参数与性能空间的局部关系追踪策略流形，高效生成高质量Pareto解。

[阅读原文](https://arxiv.org/abs/2506.04022)

## 内容

arXiv:2506.04022v3 Announce Type: replace
Abstract: Multi-objective reinforcement learning (MORL) aims at optimising several, often conflicting goals to improve the flexibility and reliability of RL in practical tasks. This is typically achieved by finding a set of diverse, non-dominated policies that form a Pareto front in the performance space. However, constructing such a policy set remains computationally demanding, as it requires finding not a single optimal policy, but a set of policies to cover a wide range of trade-offs among the objectives. We introduce LLE-MORL, an approach that traces policy manifolds by utilising the local relationship between the high-dimensional policy parameter space and the performance space. This structured representation enables an efficient search within contiguous solution domains via locally linear extrapolation, allowing for the rapid generation of high-quality solutions without extensive retraining. We also provide a theoretical analysis of the policy manifold structure in order to specify the applicability of the method. Experiments across diverse continuous control domains demonstrate that LLE-MORL consistently achieves higher Pareto front quality and efficiency than state-of-the-art approaches.
