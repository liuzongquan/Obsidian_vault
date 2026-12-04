---
title: "Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06255"
tags: ["CR-GS SLAM", "高斯泼溅SLAM", "退化场景"]
---

# Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes

提出CR-GS SLAM用聚类鲁棒三明治估计校正信息矩阵，提升弱纹理场景定位，OpenLORIS走廊误差较GS-ICP SLAM降69%，笔记本GPU上27FPS。

[阅读原文](https://arxiv.org/abs/2612.06255)

## 内容

arXiv:2612.06255v1 Announce Type: new
Abstract: Despite its ability to generate photorealistic scene reconstructions, 3D Gaussian Splatting (3DGS) SLAM still faces challenges in reliable camera tracking in scenes with limited texture or poor geometric structure. Recent approaches address degeneracies through Hessian analysis and additional constraints. However, the Hessian reflects how strongly measurements constrain the solution, not necessarily how reliable those constraints are, and may become overconfident when residuals share common errors. We propose CR-GS SLAM, a joint tracker that estimates the camera pose through a Gauss-Newton optimization over robust G-ICP residuals, a map-to-frame photometric term, and a constant-velocity motion prior. Instead of trusting each term's Hessian, we correct its information using a cluster-robust sandwich estimator over image tiles, reducing confidence along directions affected by correlated residuals. Errors shared by the whole frame, which may escape tile statistics, are addressed through innovation tests between the registration estimates and the motion prior. As a result, each source of information contributes constraints according to its estimated directional reliability. Experiments on TUM RGB-D and OpenLORIS datasets show lower ATE RMSE in structureless and self-similar environments compared with several state-of-the-art methods. On OpenLORIS corridors, our method achieves the lowest error among the evaluated methods, with up to 69% reduction compared with GS-ICP SLAM, and 21% compared with Spectral GS-SLAM. The corrected information also reduces the average normalized estimation error squared (ANEES) by approximately a factor of 2.3, while running at 27 FPS on a laptop GPU.
