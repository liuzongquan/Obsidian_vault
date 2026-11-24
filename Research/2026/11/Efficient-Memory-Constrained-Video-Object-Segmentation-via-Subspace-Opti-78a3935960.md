---
title: "Efficient Memory-Constrained Video Object Segmentation via Subspace Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28087"
tags: ["视频目标分割", "记忆压缩", "子空间迭代"]
---

# Efficient Memory-Constrained Video Object Segmentation via Subspace Optimization

提出免训练插件MSI，利用时序低秩子空间压缩视频目标分割的记忆库并保持精度。

[阅读原文](https://arxiv.org/abs/2611.28087)

## 内容

arXiv:2611.28087v1 Announce Type: cross
Abstract: Memory-based architectures for video object segmentation (VOS) have achieved remarkable performance by maintaining dense feature representations from past frames in a streaming Memory Bank. However, storing these features over time incurs substantial memory overhead and computational cost. In this work, we identify significant temporal redundancy in memory representations, where consecutive frames exhibit highly overlapping low-rank subspaces that remain stable over time. Building on this observation, we propose Memory Subspace Iteration (MSI), a training-free, model-agnostic plugin that exploits temporal subspace stability to efficiently compress streaming memory features. Extensive experiments on standard VOS benchmarks demonstrate that MSI preserves segmentation accuracy across multiple architectures while reducing the memory bank footprint by up to 25%. Our implementation is available at https://github.com/Hai-Anh-LE/MSI\_WACV2027.
