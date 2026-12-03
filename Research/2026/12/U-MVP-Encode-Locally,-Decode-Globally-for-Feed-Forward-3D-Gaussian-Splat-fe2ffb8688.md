---
title: "U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04098"
tags: ["U-MVP", "高斯泼溅", "多视角Transformer"]
---

# U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting

U-MVP按层分工做逐视角编码与跨视角解码的U形多视角Transformer，加速前馈3DGS并泛化到未见数据集。

[阅读原文](https://arxiv.org/abs/2612.04098)

## 内容

arXiv:2612.04098v1 Announce Type: new
Abstract: Multi-view transformers for feed-forward 3D reconstruction must jointly solve two tasks. They need to extract precise per-view features and reason about cross-view geometric correspondences. Existing architectures distribute cross-view attention across the network without distinguishing the roles of individual layers, leaving each layer to handle both objectives together. We revisit this design through a layer-wise probing analysis of feed-forward geometry transformers and observe that trained models tend to divide these two roles across layers. Early layers tend to specialize in per-frame feature extraction, while spatial cognition and cross-view reasoning emerge predominantly in later layers. This suggests that separating the two roles across the network can allocate compute more effectively. Building on this observation, we propose U-MVP, a U-shaped multi-view transformer for feed-forward 3D Gaussian Splatting that reflects this structure in the architecture itself. The encoder applies frame-wise attention to preserve per-view detail, the decoder introduces multi-view attention for cross-view geometric reasoning, and skip connections fuse the two streams so that appearance and geometry are recombined at decoding time. To scale to dense view regimes, we replace several global interaction blocks at the bottleneck with a grouping and swapping scheme that preserves cross-view information flow at lower cost. U-MVP performs competitively with feed-forward and optimization-based baselines across a wide range of view settings, generalizes to unseen datasets, and achieves strong results on 3D reconstruction and novel view synthesis. Project page: https://yang-gwon2.github.io/UMVP/
