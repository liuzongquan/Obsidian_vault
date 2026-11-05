---
title: "RDT-3D: Resolution-Decoupled Training for High-Fidelity 3D Geometry Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06141"
tags: ["RDT-3D", "分辨率解耦", "3D几何生成"]
---

# RDT-3D: Resolution-Decoupled Training for High-Fidelity 3D Geometry Generation

提出分辨率解耦训练RDT缓解训练与推理分辨率错配，并发布30万对512/1536分辨率3D点云数据集Dual3D-300K。

[阅读原文](https://arxiv.org/abs/2611.06141)

## 内容

arXiv:2611.06141v1 Announce Type: new
Abstract: High-fidelity 3D geometry generation requires maintaining global structural coherence alongside fine-grained surface details. While recent coarse-to-fine frameworks leverage Rotary Position Embeddings (RoPE) to condition local queries, we reveal a critical training-inference resolution discrepancy: coordinate guidance and geometric supervision are aligned during training, whereas inference decodes high-resolution geometry from coarse spatial coordinates. This mismatch introduces a severe distribution shift that degrades fine details. To overcome this, we propose Resolution-Decoupled Training (RDT), which anchors RoPE guidance at 512 resolution while supervising geometry at 1536, enabling robust detail extrapolation. Additionally, to eliminate high-resolution data bottlenecks, we present Dual3D-300K, a large-scale paired dataset comprising 300K watertight 3D point clouds explicitly aligned across 512 and 1536 resolutions. Extensive experiments demonstrate that RDT substantially improves sharp geometric regions, while Dual3D-300K offers a scalable benchmark for high-resolution 3D generation.
