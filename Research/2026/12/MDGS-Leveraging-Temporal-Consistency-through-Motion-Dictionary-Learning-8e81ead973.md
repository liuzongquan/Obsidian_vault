---
title: "MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05465"
tags: ["MDGS", "动态高斯溅射", "运动字典"]
---

# MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting

提出MDGS自监督框架，用可学习分段三次贝塞尔运动基元字典表示物体运动，并加入时间结点重参数化与伪视角增强。

[阅读原文](https://arxiv.org/abs/2612.05465)

## 内容

arXiv:2612.05465v1 Announce Type: cross
Abstract: Dynamic Gaussian Splatting has recently emerged as a high-performance paradigm for the real-time reconstruction and rendering of non-rigid scenes. Despite its potential, existing methodologies for autonomous driving often necessitate costly manual 3D annotations, such as bounding box priors and object tracks, to supervise motion decomposition. Conversely, contemporary self-supervised alternatives frequently rely on redundant motion parameterizations and uniform temporal modeling, which fail to prioritize capacity for highly dynamic frames. To address these limitations, we introduce MDGS, a self-supervised framework that represents object motion through a learnable shared dictionary of piecewise cubic B\'ezier motion primitives. Within this architecture, each Gaussian adaptively selects a sparse combination of primitives via a lightweight routing network. We further introduce learnable temporal knot reparameterization to adaptively allocate temporal modeling capacity to difficult time intervals during optimization. Finally, we propose a geometry-aware pseudo-view augmentation strategy that synthesizes intermediate supervisory views via depth warping and pose interpolation, improving training robustness under sparse viewpoint and temporal coverage.
