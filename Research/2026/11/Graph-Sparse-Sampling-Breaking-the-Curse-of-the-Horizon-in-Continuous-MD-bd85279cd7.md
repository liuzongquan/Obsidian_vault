---
title: "Graph Sparse Sampling: Breaking the Curse of the Horizon in Continuous MDP Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.05359"
tags: ["Graph Sparse Sampling", "在线规划", "连续MDP"]
---

# Graph Sparse Sampling: Breaking the Curse of the Horizon in Continuous MDP Planning

提出图稀疏采样在线规划算法GSS，跨候选决策共享采样未来，并证明其样本复杂度对规划时域为多项式依赖，长时域连续控制优于树搜索。

[阅读原文](https://arxiv.org/abs/2607.05359)

## 内容

arXiv:2607.05359v2 Announce Type: replace
Abstract: Planning under uncertainty in continuous domains is essential for autonomous systems, yet computationally demanding. Tree-based search methods such as Monte Carlo Tree Search (MCTS) remain popular, but their branching structure can require sampling budgets that grow exponentially with lookahead depth in the worst case. From a tree perspective, continuous state or action spaces become especially challenging, since the planner must decide where to search in an infinite branching hierarchy. We propose Graph Sparse Sampling (GSS), an online planning algorithm that shares sampled futures across many candidate decisions, rather than sampling separate successors for each candidate action. This branch-free graph exposes large GPU-friendly batches, while using heuristics to focus computation. We prove finite-sample performance guarantees for GSS covering full-rank or low-rank generative simulators via smoothed backups, and discrete or sampled continuous action spaces. Under suitable overlap, regularity, and action-coverage conditions, these bounds have polynomial dependence on the planning horizon, formalizing when shared futures can avoid the exponential horizon dependence of tree-shaped sparse sampling. We demonstrate continuous-control simulations where GSS substantially outperforms tree-based planners on long horizons or achieves near-optimal performance, supporting no-branching graph planning as a complementary design principle for online control.
