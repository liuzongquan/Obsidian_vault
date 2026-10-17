---
title: "Motion- and Gravity-Aware Feedforward 3D Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22177"
tags: ["3D重建", "运动先验", "特权信息"]
---

# Motion- and Gravity-Aware Feedforward 3D Reconstruction

以残差光流与重力方向作为训练期特权信息注入前馈Transformer，动态与弱几何场景重建精度提升。

[阅读原文](https://arxiv.org/abs/2610.22177)

## 内容

arXiv:2610.22177v1 Announce Type: cross
Abstract: Feed-forward transformer models have recently achieved strong performance in multi-view 3D reconstruction, but they still rely primarily on appearance-based attention and often struggle in dynamic scenes with weak geometric cues. In this work, we introduce a motion- and gravity-aware framework under the Learning Using Privileged Information (LUPI) paradigm. During training, residual optical flow and gravity direction are provided as privileged signals to guide geometric representation learning; during inference, the model uses standard visual inputs only.
We integrate these priors into transformer backbones with lightweight architectural changes, preserving feed-forward efficiency. Experiments on standard benchmarks show consistent gains in reconstruction accuracy and robustness, especially in scenes with dynamic objects, ambiguous structure, and challenging camera motion. Our analysis further shows that the optimal injection stage is backbone-dependent: middle-layer integration is generally preferable for VGGT, while late-stage integration is more effective for {\pi}3. These results suggest that LUPI offers a practical way to inject motion and physical priors into feed-forward 3D reconstruction without increasing test-time complexity.
