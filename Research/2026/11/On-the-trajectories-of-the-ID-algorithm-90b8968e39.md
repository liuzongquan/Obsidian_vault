---
title: "On the trajectories of the ID algorithm"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25877"
tags: ["ID算法", "因果推断", "嵌套深度"]
---

# On the trajectories of the ID algorithm

分析ID算法输出公式的调用轨迹，刻画外层求和、比值与嵌套深度的结构约束。

[阅读原文](https://arxiv.org/abs/2611.25877)

## 内容

arXiv:2611.25877v1 Announce Type: cross
Abstract: The ID algorithm decides whether an interventional distribution can be computed from observational data and, when it can, returns a formula in which products, ratios and summations of conditional probabilities are nested inside one another. We study these formulas by following the trajectories of the calls of the algorithm, each of which ends with a tail (an alternation of lines 7 and 2) and an exit, and we derive two main results. First, line~4 and the exit lines fix the single outer summation of the output, while the tail forms everything inside it, both the inner summations and the ratios. Second, a ratio keeps a summation in its denominator only when a repetition of the tail is entangled, and a test of ancestry in the original graph decides, before any formula is computed, whether a topological order can be chosen so as to avoid it. We also derive a bound on the nesting depth of the output, and show a simple ``dimensional'' count that every output has to satisfy. Together, these results constrain the form of an ID output and guide its implementation and simplification.
