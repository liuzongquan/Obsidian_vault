---
title: "TopoPrune: Robust Data Pruning via Unified Latent Space Topology"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.02739"
tags: ["TopoPrune", "数据剪枝", "拓扑"]
---

# TopoPrune: Robust Data Pruning via Unified Latent Space Topology

提出双尺度拓扑数据剪枝框架TopoPrune，在90%剪枝率下保持高精度，并对特征噪声与跨架构迁移更稳健。

[阅读原文](https://arxiv.org/abs/2602.02739)

## 内容

arXiv:2602.02739v3 Announce Type: replace-cross
Abstract: Geometric data pruning methods, while practical for leveraging pretrained models, are fundamentally unstable. Their reliance on extrinsic geometry renders them highly sensitive to latent space perturbations, causing performance to degrade during cross-architecture transfer or in the presence of feature noise. We introduce TopoPrune, a framework which resolves this challenge by leveraging topology to capture the stable, intrinsic structure of data. TopoPrune operates at two scales, (1) utilizing a topology-aware manifold approximation to establish a global low-dimensional embedding of the dataset. Subsequently, (2) it employs differentiable persistent homology to perform a local topological optimization on the manifold embeddings, ranking samples by their structural complexity. We demonstrate that our unified dual-scale topological approach ensures high accuracy and precision, particularly at significant dataset pruning rates (e.g., 90%). Furthermore, through the inherent stability properties of topology, TopoPrune is (a) exceptionally robust to noise perturbations of latent feature embeddings and (b) demonstrates superior transferability across diverse network architectures. This study demonstrates a promising avenue towards stable and principled topology-based frameworks for robust data-efficient learning.
