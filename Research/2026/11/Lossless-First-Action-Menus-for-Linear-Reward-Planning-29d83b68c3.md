---
title: "Lossless First-Action Menus for Linear-Reward Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19795"
tags: ["线性奖励规划", "动作菜单", "计算复杂性"]
---

# Lossless First-Action Menus for Linear-Reward Planning

研究线性奖励多目标规划的首动作菜单，证明无损菜单需覆盖特征多面体所有顶点并分析复杂度。

[阅读原文](https://arxiv.org/abs/2611.19795)

## 内容

arXiv:2611.19795v1 Announce Type: new
Abstract: We study sequential decision making where an agent reserves a minimum menu of initial actions before multi-objective trade-offs are revealed, followed by unrestricted continuation planning once linear reward weights arrive. We prove that a menu preserves the unrestricted optimal return across all linear scalarizations if and only if its reachable continuations cover all vertices of the full feature polytope. This geometric equivalence yields an output-sensitive algorithm that is fixed-parameter tractable in the vertex count, combining scalar backward induction with oracle-based facet identification. On explicitly layered graphs with unit feature increments, menu verification is coNP-complete and synthesis is complete for the second existential level of the polynomial hierarchy, even under additive loss strictly below one. In fixed dimensions two and higher, verification is polynomial whereas synthesis remains NP-complete, while one-dimensional instances admit polynomial-time solutions.
