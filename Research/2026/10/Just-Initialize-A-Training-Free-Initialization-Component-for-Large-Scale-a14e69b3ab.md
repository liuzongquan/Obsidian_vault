---
title: "Just Initialize: A Training-Free Initialization Component for Large-Scale Routing Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.35443"
tags: ["路径优化", "TSP初始化", "70倍加速"]
---

# Just Initialize: A Training-Free Initialization Component for Large-Scale Routing Optimization

提出免训练、求解器无关的初始化组件Just Initialize，将大规模路径实例压缩到代理空间优化，1K-100K节点上平均约70倍加速。

[阅读原文](https://arxiv.org/abs/2609.35443)

## 内容

arXiv:2609.35443v3 Announce Type: replace
Abstract: Large-scale routing problems are difficult to solve efficiently as their search spaces grow rapidly with problem size. Existing approaches primarily improve the optimization procedure itself, often at increasing computational cost. We instead shift the focus to a useful initialization that can be refined into a high-quality solution with limited downstream refinement. We propose Just Initialize, a training-free and solver-agnostic initialization component for large-scale routing optimization. Just Initialize compresses a large routing instance into a compact surrogate space, optimizes its global routing structure, and recovers the resulting solution as an optimization-friendly starting point in the original space. Extensive experiments on Traveling Salesman Problems (TSPs), Capacitated Vehicle Routing Problems (CVRPs), Vehicle Routing Problems with Time Windows (VRPTWs), and Prize-Collecting Traveling Salesman Problems (PCTSPs) demonstrate that Just Initialize achieves high-quality solutions comparable to or better than state-of-the-art methods while substantially reducing computational cost across instances ranging from 1K to 100K nodes, including an average speedup of approximately 70$\times$, sub-second runtimes on 10K-node instances, and runtimes within tens of seconds on 100K-node instances.
