---
title: "LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41903"
tags: ["LoopCA", "4D世界模型", "相机动作控制"]
---

# LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control

提出循环双流扩散Transformer做具身4D世界建模，参数减少35.7%，策略增强后操作成功率提升61.8个百分点。

[阅读原文](https://arxiv.org/abs/2611.41903)

## 内容

arXiv:2611.41903v1 Announce Type: new
Abstract: Anticipating how actions and cameras reshape the observed world is central to embodied intelligence. Joint embodied 4D world models achieve this by predicting future appearance and 3D geometry, serving as learned simulators for policy training and data generation. Video diffusion Transformers have become the mainstream backbone for such models, but face two challenges in robotics. First, joint appearance-geometry generation increases both parameters and latency with depth, making deployment on robots costly. Second, generalized camera-action control remains challenging, as actions and cameras are heterogeneous modalities lacking unified alignment. We present LoopCA, a looped dual-stream diffusion Transformer for efficient and accurate 4D world modeling under generalized camera-action control. LoopCA jointly generates RGB videos and pointmaps through dual streams that share a backbone, using stop-gradient laterals to pass RGB context to geometry. A looped core with logical-depth-specific conditioning and multi-exit supervision reduces backbone parameters and enables adjustable inference depth for lower latency. We render camera parameters and robot motion onto a shared pixel grid as per-pixel Pl\"ucker ray fields and Rendering-Aligned Action Fields (RAAFs), aligning camera and action conditions. On a camera-diverse RoboTwin benchmark, LoopCA achieves 27.91 dB PSNR and 3.67 cm 3D point error while reducing parameters by 35.7% relative to the non-looped baseline. Furthermore, two-loop inference reduces latency by 25.7% with only a 0.15 dB PSNR drop, and augmenting policies with LoopCA-generated views raises manipulation success by 61.8 percentage points. These results establish LoopCA as an efficient, accurate, and controllable 4D world model for robotics.
