---
title: "On the Informativeness of Structural Stability Bounds for GNNs: GINs versus GATs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25603"
tags: ["GIN", "GATv1", "稳定性界"]
---

# On the Informativeness of Structural Stability Bounds for GNNs: GINs versus GATs

推导GIN与单头GATv1在边扰动下的结构稳定性界，并与扰动无关的直径界比较。

[阅读原文](https://arxiv.org/abs/2611.25603)

## 内容

arXiv:2611.25603v1 Announce Type: cross
Abstract: Stability bounds for graph neural networks limit how much node representations can drift when the graph changes, but they are rarely compared with the simplest alternative: a bound on the distance between any two outputs, whatever the graph. We derive structural stability bounds for Graph Isomorphism Networks (GINs) and single-head GATv1 networks under deterministic edge perturbations that need not be small, and compare each with such a perturbation-independent diameter bound. For GINs, we characterize exactly when the stability bound is tighter, through a condition linking perturbation size, depth and maximum degree; it holds with a wide margin on Cora, but fails beyond a few layers on the low-degree MUTAG graphs. For GATv1, the bound is never tighter, which calls for analyses based on attention masses.
