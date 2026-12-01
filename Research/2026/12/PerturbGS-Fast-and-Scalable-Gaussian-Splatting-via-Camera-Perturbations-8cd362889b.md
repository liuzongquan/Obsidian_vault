---
title: "PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39362"
tags: ["PerturbGS", "高斯泼溅", "相机扰动"]
---

# PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations

提出PerturbGS用相机扰动识别深度不一致点云并剪枝低贡献高斯，实现稠密和稀疏视图下快速可扩展3DGS重建。

[阅读原文](https://arxiv.org/abs/2611.39362)

## 内容

arXiv:2611.39362v1 Announce Type: new
Abstract: Fast and scalable 3D Gaussian Splatting (3DGS) reconstruction from unposed input views requires both computational efficiency and geometric reliability. With dense views, Structure-from-Motion (SfM) preprocessing dominates the total reconstruction time, and initializing Gaussians from the pixel-wise predictions of a 3D vision foundation model (3D-VFM) can exhaust GPU memory. With sparse views, wide baselines can cause SfM registration to fail, and pose and depth errors in the predictions of the 3D-VFM can introduce artifacts in novel views. We propose PerturbGS, a view-count-agnostic framework for fast and scalable 3DGS reconstruction from both dense and sparse views. Our key insight is to use camera perturbations to expose geometric ambiguity before and during 3DGS training. Before 3DGS training, our Camera-Perturbation-based Initialization (CPI) identifies depth-inconsistent point clouds through camera perturbations and removes them along with duplicate point clouds, yielding a compact initialization for 3DGS training. During 3DGS training, our Camera-Perturbation-based Adaptive density control (CPA) prunes Gaussians with low rendering contribution across input and perturbed views. Through camera perturbations, our CPA also groups Gaussians and densifies them group-wise, which limits the redundant growth of Gaussians. Our PerturbGS reconstructs 3D scenes from dense views where previous methods exhaust GPU memory and produces sharper novel views with reduced artifacts from sparse views.
