---
title: "Linear Query Approximation Algorithms for Non-monotone Submodular Maximization under Knapsack Constraint"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2305.10292"
tags: ["子模最大化", "背包约束", "近似算法"]
---

# Linear Query Approximation Algorithms for Non-monotone Submodular Maximization under Knapsack Constraint

首次给出背包约束下非单调子模最大化的两个线性查询复杂度常数近似算法，确定性因子6+ε、随机化因子4+ε，并在三个应用中验证查询量显著减少。

[阅读原文](https://arxiv.org/abs/2305.10292)

## 内容

arXiv:2305.10292v3 Announce Type: replace-cross
Abstract: This work, for the first time, introduces two constant factor approximation algorithms with linear query complexity for non-monotone submodular maximization over a ground set of size $n$ subject to a knapsack constraint, $\mathsf{DLA}$ and $\mathsf{RLA}$. $\mathsf{DLA}$ is a deterministic algorithm that provides an approximation factor of $6+\epsilon$ while $\mathsf{RLA}$ is a randomized algorithm with an approximation factor of $4+\epsilon$. Both run in $O(n \log(1/\epsilon)/\epsilon)$ query complexity. The key idea to obtain a constant approximation ratio with linear query lies in: (1) dividing the ground set into two appropriate subsets to find the near-optimal solution over these subsets with linear queries, and (2) combining a threshold greedy with properties of two disjoint sets or a random selection process to improve solution quality. In addition to the theoretical analysis, we have evaluated our proposed solutions with three applications: Revenue Maximization, Image Summarization, and Maximum Weighted Cut, showing that our algorithms not only return comparative results to state-of-the-art algorithms but also require significantly fewer queries.
