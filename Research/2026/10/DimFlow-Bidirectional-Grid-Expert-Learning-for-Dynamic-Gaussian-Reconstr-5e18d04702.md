---
title: "DimFlow: Bidirectional Grid-Expert Learning for Dynamic Gaussian Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34952"
tags: ["DimFlow", "动态高斯", "4D重建"]
---

# DimFlow: Bidirectional Grid-Expert Learning for Dynamic Gaussian Reconstruction

提出网格与坐标专家双向交互的动态高斯重建框架，三数据集平均PSNR 39.73dB。

[阅读原文](https://arxiv.org/abs/2610.34952)

## 内容

arXiv:2610.34952v1 Announce Type: new
Abstract: Dynamic Gaussian reconstruction requires compact scene features to support coordinated changes in geometry and appearance. A factorized grid provides efficient local queries, but accurate interpolation alone does not ensure that the resulting dynamic attributes remain compatible across space and time. We introduce DimFlow, a framework that learns these features through bidirectional interaction between a multi-resolution grid and a coordinate-based expert branch. Feature-level adversarial alignment connects their distributions, adaptive fusion transfers complementary information, and activation-masked residual feedback refines the grid during training. Four attribute experts organize deformation, rotation, opacity, and temporal information before Gaussian rendering. In the aggregate comparison across D-NeRF, HyperNeRF, and DAVIS, DimFlow achieves 39.73 dB PSNR, improving on 4D-GS by 1.92 dB while matching its reported 85 FPS rendering speed. The model occupies 18.9 MB, compared with 18.3 MB for 4D-GS. Component and attribute-expert ablations reveal complementary contributions from feature alignment, adaptive exchange, and temporal processing.
