---
title: "SILSA: Sliding-Window Slice Latents for Topology-Preserving High-Resolution 3D Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02201"
tags: ["SILSA", "3D生成", "切片潜变量"]
---

# SILSA: Sliding-Window Slice Latents for Topology-Preserving High-Resolution 3D Generation

提出以滑动窗口切片潜变量表示形状的3D生成框架，加入切片级拓扑监督，PSNR提升24.4%且Token用量大幅减少。

[阅读原文](https://arxiv.org/abs/2610.02201)

## 内容

arXiv:2610.02201v2 Announce Type: replace-cross
Abstract: High-resolution 3D generation increasingly relies on voxel latents and multi-stage pipelines that first predict active structure and then synthesize local geometry. While effective, this design fragments continuous surfaces into many local tokens, inflates generation cost, and often weakens topological consistency for thin or highly connected shapes. We introduce SILSA, a topology-aware 3D generation framework that represents shapes with compact sliding-window slice latents. Instead of generating expensive voxel tokens, SILSA uses a fixed set of overlapping slices along the three canonical axes, where each token summarizes a local depth window to preserve cross-sectional continuity and support single-stage rectified-flow generation. A Slice VAE encodes oriented surface samples into multi-axis slice latents and reconstructs them with a sparse volumetric decoder, while a Volumetric Anchor Lattice coordinates directional slice streams through a shared 3D workspace. To encourage structural fidelity, we introduce slice-level topology supervision that matches persistence diagrams and aligns Betti transitions across neighboring slices. Experiments show that SILSA improves structural fidelity while substantially reducing generation cost. SILSA improves PSNR by $24.4\%$, coverage by $6.07$ absolute points, and Betti error by $9.2\%$ over the strongest baseline, while using $70.0\%$ fewer tokens than the next-most compact baseline and over $98\%$ fewer tokens than sparse or hierarchical tokenizers. Qualitative results further show improved preservation of thin structures, repeated components, and long-range connectivity.
