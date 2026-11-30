---
title: "Rattan: Growing Meshes with Structured Discrete Flows"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36991"
tags: ["Rattan", "网格生成", "离散流"]
---

# Rattan: Growing Meshes with Structured Discrete Flows

Rattan用连续时间马尔可夫链的Octree Flow与Edge Flow原生生成网格，在点云条件和单图任务提升质量。

[阅读原文](https://arxiv.org/abs/2611.36991)

## 内容

arXiv:2611.36991v1 Announce Type: new
Abstract: Generative modeling of unstructured meshes requires learning a distribution over vertex sets of varying cardinality and their combinatorial connectivity. Existing approaches typically transform meshes into alternative representations: autoregressive models serialize meshes into sequences, imposing an artificial ordering, while latent diffusion models rely on specialized autoencoders to map discrete mesh structures into continuous latent spaces. In contrast, we introduce \textbf{Rattan}: a unified continuous-time Markov chain (CTMC) framework that generates meshes from scratch through progressive discrete structural transitions. This supports native, parallelizable mesh generation without serialization or learned latents. Specifically, \textbf{Octree Flow} expands an octree across depths to adaptively resolve variable-cardinality vertices, while \textbf{Edge Flow} progressively inserts edges via vertex-centered proposals to establish sparse connectivity. On point-cloud-conditioned benchmarks, Octree Flow and Edge Flow each surpass prior state-of-the-art counterparts, and together Rattan outperforms existing methods by a large margin, including when converting generated dense meshes into compact artistic meshes, while converging up to an order of magnitude faster in training across vertex and connectivity generation. Rattan further generalizes to single-image-to-mesh generation with better geometric and topological quality. More broadly, our formulation offers a general recipe for variable-cardinality structures grown through discrete transitions.
