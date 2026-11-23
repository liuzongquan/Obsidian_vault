---
title: "ESSI: Computationally Efficient Semantic Search for Sparse Autoencoder Concepts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27921"
tags: ["ESSI", "稀疏自编码器", "概念特征选择"]
---

# ESSI: Computationally Efficient Semantic Search for Sparse Autoencoder Concepts

提出ESSI，用分割掩码标注激活并通过二分搜索最小SAE特征集训练线性分类器，低成本实现概念插入与物体遗忘。

[阅读原文](https://arxiv.org/abs/2611.27921)

## 内容

arXiv:2611.27921v1 Announce Type: new
Abstract: Sparse autoencoders (SAEs) decompose diffusion model activations into interpretable features, but steering a model with them requires identifying which features map to a given semantic concept, if any. Existing methods for this concept to feature task are expensive, relying on grid searches or repeated passes through the frozen UNet. We propose Efficient Semantic Sparse Identification (ESSI). Using segmentation masks to label SDXL activations as concept or non-concept, ESSI ranks SAE features and binary-searches for the smallest set on which a linear classifier still separates positive from negative samples while not falling below a performance threshold, then reuses that classifier to calibrate the steering strength. We evaluate the same selected features on both concept insertion and object unlearning. Compared with prior work, ESSI is as cheap or cheaper, and performs well on both insertion and removal.
