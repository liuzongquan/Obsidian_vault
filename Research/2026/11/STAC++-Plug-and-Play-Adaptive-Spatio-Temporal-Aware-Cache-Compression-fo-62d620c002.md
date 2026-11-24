---
title: "STAC++: Plug-and-Play Adaptive Spatio-Temporal Aware Cache Compression for Streaming 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28793"
tags: ["STAC++", "KV缓存压缩", "3D重建"]
---

# STAC++: Plug-and-Play Adaptive Spatio-Temporal Aware Cache Compression for Streaming 3D Reconstruction

提出免训练STAC++，用自适应八叉树KV缓存与响应感知压缩压缩流式3D重建空间记忆，支持无界场景长序列。

[阅读原文](https://arxiv.org/abs/2611.28793)

## 内容

arXiv:2611.28793v1 Announce Type: cross
Abstract: Streaming 3D reconstruction must preserve geometry under limited memory, yet STAC's fixed-resolution spatial key-value (KV) cache grows as scenes expand. We propose STAC++, a plug-and-play, training-free framework that compresses and reuses spatial memory for long-term reconstruction in unbounded scenes. Adaptive Spatial KV Cache (ASKC) organizes KV states into an octree with adaptive resolutions across regions and layers. Response-Aware Cache Compression (RACC) guides KV merging by measuring attention-output changes, balancing storage savings with geometric preservation. Temporal Context Refinement (TCR) reuses cached intermediate features and recomputes only a short backbone suffix to refine historical predictions with later observations. Integrated into four pretrained streaming backbones, STAC++ reduces spatial memory consumption while maintaining competitive reconstruction quality on long sequences and large scenes, with further quality gains from refinement at limited computational overhead. The code will be made publicly available upon acceptance.
