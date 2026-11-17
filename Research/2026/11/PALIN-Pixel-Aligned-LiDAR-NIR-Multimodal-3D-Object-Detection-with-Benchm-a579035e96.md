---
title: "PALIN: Pixel-Aligned LiDAR-NIR Multimodal 3D Object Detection with Benchmark"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19485"
tags: ["PALIN", "LiDAR-NIR", "3D检测"]
---

# PALIN: Pixel-Aligned LiDAR-NIR Multimodal 3D Object Detection with Benchmark

构建像素对齐的LiDAR-NIR多模态3D检测数据集PALIN，并提出Cross-Mamba融合框架CMambaFusion。

[阅读原文](https://arxiv.org/abs/2611.19485)

## 内容

arXiv:2611.19485v1 Announce Type: new
Abstract: 3D object detection is critical for intelligent transportation systems. LiDAR has been widely adopted for accurate geometric measurements; however, purely geometric representations remain ambiguous under sparse observations and occlusions, while cross-sensor multimodal fusion suffers from calibration and synchronization errors. To overcome these challenges, we leverage an Ouster LiDAR to construct PALIN (Pixel-Aligned LiDAR-NIR), a large-scale intrinsically pixel-aligned multimodal dataset jointly capturing geometry and NIR intensity, comprising approximately 8,000 annotated frames from static urban intersections and diverse mobile suburban scenes. Building upon this dataset, we propose CMambaFusion, a novel fusion framework consisting of a four-directional Cross-Mamba module for bidirectional cross-modal interaction and a Gated Concat-Mamba module for joint feature refinement. Extensive experiments demonstrate that PALIN enables effective multimodal learning, and CMambaFusion achieves superior accuracy-efficiency trade-offs over both LiDAR-only and representative fusion baselines.
