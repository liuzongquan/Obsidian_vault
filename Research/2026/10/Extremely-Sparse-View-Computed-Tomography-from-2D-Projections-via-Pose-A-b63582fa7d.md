---
title: "Extremely Sparse-View Computed Tomography from 2D Projections via Pose-Aware Diffusion Priors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38319"
tags: ["稀疏视角CT", "扩散先验", "位姿感知"]
---

# Extremely Sparse-View Computed Tomography from 2D Projections via Pose-Aware Diffusion Priors

仅用每样本单张二维投影训练位姿感知扩散先验，在1、4、8视角CT重建上优于需稠密体数据的基线。

[阅读原文](https://arxiv.org/abs/2610.38319)

## 内容

arXiv:2610.38319v1 Announce Type: cross
Abstract: Extremely sparse-view computed tomography (xSV-CT) is critical when scanning time, motion, or radiation tolerance limits each scan to only a few projections. In many such scenarios, the same acquisition limits also constrain dataset construction, making pre-reconstructed 3D volumes from dense scans unavailable. This exposes a gap in current sparse-view approaches: Optimization-based methods, which use the sparse measurements directly but lack data-driven priors to suppress artifacts, and learning-based methods, which use strong priors but usually require densely scanned training volumes acquired outside the xSV-CT regime. We study this train-sparse / infer-sparse setting by learning a pose-aware diffusion prior from one 2D projection per training sample, then guiding diffusion sampling with measured-view fidelity, shared-volume reprojection, and projection-physics consistency for tomographic reconstruction. On two public CT datasets across 1-, 4-, and 8-view settings, the proposed method achieves the best novel-view synthesis scores and best or competitive reconstruction quality compared with baselines that use dense-volume supervision.
