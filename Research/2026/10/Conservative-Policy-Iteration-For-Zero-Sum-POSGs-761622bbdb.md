---
title: "Conservative Policy Iteration For Zero-Sum POSGs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36847"
tags: ["POSG", "策略迭代", "零和博弈"]
---

# Conservative Policy Iteration For Zero-Sum POSGs

提出面向有限时域零和部分可观测随机博弈的近似策略迭代算法，在大时域上改善运行时间与可利用度权衡。

[阅读原文](https://arxiv.org/abs/2610.36847)

## 内容

arXiv:2610.36847v1 Announce Type: new
Abstract: Occupancy-state reductions make dynamic programming possible for zero-sum partially observable stochastic games (zs-POSGs). Existing point-based solvers usually optimise a central value function. This restores Bellman recursion, but it requires point-based updates over high-dimensional occupancy spaces. We introduce an approximate policy-iteration algorithm for finite-horizon zs-POSGs. The method maintains one policy per player and updates both jointly along occupancy trajectories induced by conservative policy updates. Instead of approximating a full central value function, each update uses a single supporting hyperplane induced by the current joint policy. The algorithm alternates local policy improvements, conservative updates, and persistent exploration. Computation is therefore concentrated on occupancy regions where the current joint policy is exploitable. On finite-horizon zero-sum POSG benchmarks, the method is competitive at small horizons and often improves the runtime-exploitability trade-off at larger horizons compared with PBVI, HSVI, and CFR+.
