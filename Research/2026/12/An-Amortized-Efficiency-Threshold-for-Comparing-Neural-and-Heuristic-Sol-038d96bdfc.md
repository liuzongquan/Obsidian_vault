---
title: "An Amortized Efficiency Threshold for Comparing Neural and Heuristic Solvers in Combinatorial Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14624"
tags: ["AET", "神经求解器", "能耗对比"]
---

# An Amortized Efficiency Threshold for Comparing Neural and Heuristic Solvers in Combinatorial Optimization

提出摊销效率阈值AET衡量神经求解器需解多少实例才能回收训练能耗，以CVRP案例对比混合遗传搜索。

[阅读原文](https://arxiv.org/abs/2605.14624)

## 内容

arXiv:2605.14624v3 Announce Type: replace-cross
Abstract: Neural optimization solvers require energy for training before they can solve new instances. We define the Amortized Efficiency Threshold (AET) as the number of instances needed to recover this training cost through energy savings relative to a fixed heuristic baseline. Both solvers must meet a stated solution-quality requirement. The threshold accounts for training energy and the energy used to solve instances, including the effect of processing them together in batches. We illustrate the framework through a case study of the capacitated vehicle routing problem, comparing different neural networks with hybrid genetic search on two problem sizes and two computing platforms. Neural solvers can recover their training cost against a heuristic given a long search budget. However, shorter heuristic runs that satisfy the same quality requirement remain less energy intensive than the admissible neural policies tested. The study shows how AET can guide deployment choices by making the effects of training cost, batch size and baseline choice explicit.
