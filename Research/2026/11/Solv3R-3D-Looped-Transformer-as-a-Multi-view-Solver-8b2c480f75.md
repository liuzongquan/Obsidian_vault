---
title: "Solv3R: 3D Looped Transformer as a Multi-view Solver"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02857"
tags: ["Solv3R", "多视图几何", "循环Transformer"]
---

# Solv3R: 3D Looped Transformer as a Multi-view Solver

提出循环Transformer多视图求解器，更新算子与迭代次数无关，可离线与增量重建、重定位和流式处理，无需任务特定模块。

[阅读原文](https://arxiv.org/abs/2611.02857)

## 内容

arXiv:2611.02857v2 Announce Type: replace
Abstract: Classical structure-from-motion reconstruction proceeds iteratively, refining camera poses and scene geometry from a current estimate. This allows maps to easily expand without recomputing solved views, or geometry estimates to improve as more observations are provided. Most geometric foundation models, however, predict entire geometry in a single forward pass or update a recurrent state as frames arrive sequentially, making this expansion and refinement non-trivial. We introduce Solv3R, a looped transformer that learns to continue solving multi-view geometry from its current state. Importantly, its update operator is independent of the iteration count, allowing previously refined and newly introduced views to be updated jointly or selectively, regardless of how ``solved'' they are. We train the operator to preserve accurate reconstructions under continued iteration and correct inaccurate states, enabling refinement of fixed image collections and integration of new observations. Representations of solved views can also be cached once and reused as geometric context across iterations, enabling compact and efficient key-value caching. We analyze the solver dynamics and compare it with the state-of-the-art, showing that a single learned solver supports offline and incremental reconstruction, relocalization, and streaming without task-specific training or learned modules. The code and model are available at https://github.com/ubc-vision/solv3r.
