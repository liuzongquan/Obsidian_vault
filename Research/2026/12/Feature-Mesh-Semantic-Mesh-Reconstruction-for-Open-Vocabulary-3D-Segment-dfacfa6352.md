---
title: "Feature-Mesh: Semantic Mesh Reconstruction for Open-Vocabulary 3D Segmentation within One Minute"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04966"
tags: ["开放词汇3D分割", "语义网格", "快速重建"]
---

# Feature-Mesh: Semantic Mesh Reconstruction for Open-Vocabulary 3D Segmentation within One Minute

Feature-Mesh以顶点级语言特征的语义网格实现开放词汇3D分割，重建效率提升50–290倍且一分钟内完成。

[阅读原文](https://arxiv.org/abs/2612.04966)

## 内容

arXiv:2612.04966v1 Announce Type: new
Abstract: Open-vocabulary 3D segmentation is an important task for many downstream applications. However, existing methods typically rely on time-consuming optimization-based solutions, which severely limit their applicability. In this paper, we introduce Feature-Mesh, an efficient solution for accurate 3D segmentation by proposing a semantic mesh representation that encodes vertex-wise language features based on basic mesh properties. To reconstruct the semantic mesh, we first integrate 3D priors from a 3D foundation model into the classical Truncated Signed Distance Function (TSDF) framework to recover basic properties, including geometry and appearance. Subsequently, we develop an optimization-free lifting approach for reconstructing vertex-wise language features, which consists of three key designs: principal CLIP feature compression, multi-view mesh feature fusion, and mesh-based feature smoothing. Extensive experiments on two standard benchmarks demonstrate that our method achieves superior performance while significantly improving reconstruction efficiency by 50-290$\times$ (i.e., $\leq$ 1 minute on average). Beyond the open-vocabulary setting, the same representation naturally extends to 3D instance segmentation and 3D visual question answering with superior performance over baselines, confirming its generality.
