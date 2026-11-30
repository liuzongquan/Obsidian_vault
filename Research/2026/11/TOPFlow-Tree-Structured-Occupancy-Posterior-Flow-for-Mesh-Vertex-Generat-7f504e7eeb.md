---
title: "TOPFlow: Tree-Structured Occupancy Posterior Flow for Mesh Vertex Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37005"
tags: ["TOPFlow", "网格顶点生成", "八叉树占用"]
---

# TOPFlow: Tree-Structured Occupancy Posterior Flow for Mesh Vertex Generation

提出TOPFlow，用树结构占用后验流生成低多边形网格顶点，在多个数据集降低Chamfer与Hausdorff距离。

[阅读原文](https://arxiv.org/abs/2611.37005)

## 内容

arXiv:2611.37005v1 Announce Type: new
Abstract: Accurate mesh vertex generation requires capturing spatial dependencies to preserve geometric detail and coherent local structure. We propose TOPFlow, a Tree-Structured Occupancy Posterior Flow framework for low-poly mesh vertex generation. TOPFlow represents vertex sets as sparse octree occupancy and learns a joint posterior over valid child-cell occupancy patterns. A shared spatial conditional tree uses global shape context and the complete preceding decision history to model dependencies across spatial subregions. Maximizing complete-pattern likelihood provides discrete supervision, while exact computation of the posterior mean drives coarse-to-fine continuous generation. The same posterior supports independent temperature control over occupied-child count and spatial layout at coarse and fine scales. Experiments on Objaverse, Toys4K, and DenseMesh demonstrate improved vertex layouts and final-mesh geometric fidelity. Against an octree flow baseline, TOPFlow reduces density-aware Chamfer distance by 14.2-17.4% and final-mesh Hausdorff distance by 26.0-35.7% on Objaverse and Toys4K, with only a 0.034% increase in vertex-generator parameters. It achieves the best final-mesh Chamfer distance and normal consistency among the evaluated autoregressive and diffusion-based methods across all three datasets.
