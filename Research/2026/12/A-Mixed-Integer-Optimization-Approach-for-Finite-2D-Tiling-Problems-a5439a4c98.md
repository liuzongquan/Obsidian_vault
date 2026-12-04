---
title: "A Mixed-Integer Optimization Approach for Finite 2D Tiling Problems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 69
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06175"
tags: ["二维铺砌", "MI-SOCP", "Tangram"]
---

# A Mixed-Integer Optimization Approach for Finite 2D Tiling Problems

提出混合整数二阶锥规划加精调的两阶段二维多边形铺砌求解框架，在七巧板基准上高效得到连续坐标解。

[阅读原文](https://arxiv.org/abs/2612.06175)

## 内容

arXiv:2612.06175v1 Announce Type: new
Abstract: Two-dimensional (2D) polygonal tiling presents challenging optimization tasks due to the combinatorial explosion of valid arrangements. We introduce a mixed-integer second-order cone programming (MI-SOCP) framework that maps the continuous search space to a discrete lattice grid, producing initial approximate solutions with grid-restricted translations. A final Fine-Tuning Optimization (FTO) stage then refines these discrete translations into continuous coordinates. To ensure computational tractability over large variable spaces, an efficient geometric preprocessing pipeline prunes symmetric and redundant topological states prior to optimization. Experiments on benchmark Tangram puzzles demonstrate that this approach efficiently yields high-quality approximate solutions, which are subsequently refined into continuous-coordinate configurations that satisfy a strict numerical geometric criterion. Our method can be generalized to 3D and other 2D tiling problems, with potential applications to DNA computing, to packing structures for advanced manufacturing and to spatial optimization.
