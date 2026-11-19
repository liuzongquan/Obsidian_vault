---
title: "When Does Reallocating a Sampling Budget Pay? Instance-wise Allocation for Neural Routing Solvers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.27917"
tags: ["神经路由求解器", "采样预算", "POMO"]
---

# When Does Reallocating a Sampling Budget Pay? Instance-wise Allocation for Neural Routing Solvers

用精确best-of-k曲线衡量采样预算非均匀分配的收益，发现增益由工作负载难度离散度而非均值决定。

[阅读原文](https://arxiv.org/abs/2609.27917)

## 内容

arXiv:2609.27917v2 Announce Type: replace-cross
Abstract: Neural routing solvers sample many solutions per instance and keep the best, with the same number of samples for every instance. We measure how much a non-uniform split of the same total budget is worth and which property of a workload decides it. Best-of-k curves estimated by averaging random orderings of stored samples overstate the gain, and deciding on one half of the samples while evaluating on the other understates it; we use exact best-of-k curves, a U-statistic over all orderings. For three pretrained solvers (POMO, the Attention Model and Sym-NCO) on the traveling salesman problem, reallocation reduces the total optimality gap by at most 2.5% on the training distribution, so uniform allocation is close to optimal there. On workloads that mix in out-of-distribution instances it reduces the gap by 11.8-13.3% (1.1-1.8% of tour length) for the two solvers that degrade under the shift, and almost nothing for the one that does not. Across two heterogeneity mechanisms, three solvers, two confirmation collections and budgets of 25 to 200 samples per instance, the gain is predicted by the spread of difficulty within a workload, not its average. Allocating on a power-law curve fitted to twenty charged probe samples per instance recovers 88-93% of the uncharged optimum; successive halving does worse. A 2-opt local search, however, removes most of the gap at negligible cost, after which reallocation adds a few hundredths of a percent of tour length.
