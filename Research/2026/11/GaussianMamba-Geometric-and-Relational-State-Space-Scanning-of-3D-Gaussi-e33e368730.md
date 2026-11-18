---
title: "GaussianMamba: Geometric and Relational State Space Scanning of 3D Gaussian Primitives"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22742"
tags: ["GaussianMamba", "3D高斯", "语义占用"]
---

# GaussianMamba: Geometric and Relational State Space Scanning of 3D Gaussian Primitives

提��几何与特征语义双分支Mamba扫描3D高斯基元，在nuScenes与KITTI-360语义占用任务上稳定优于GaussianFormer系列。

[阅读原文](https://arxiv.org/abs/2611.22742)

## 内容

arXiv:2611.22742v1 Announce Type: new
Abstract: 3D semantic occupancy prediction requires representing complex spatial structures and modeling contextual relationships across a scene. 3D Gaussian primitives provide a sparse and adaptive representation of scene geometry and semantics, while Mamba offers efficient sequence modeling for capturing dependencies among primitives. However, Gaussian primitives are irregular and unordered, making sequence construction challenging, as conventional spatial ordering may overlook their anisotropic geometry and feature-semantic relationships. In this paper, we present GaussianMamba, a dual-branch Mamba framework that explicitly incorporates Gaussian-specific geometric and feature-semantic relationships into complementary scanning strategies. The first branch refines a locality-preserving traversal using anisotropic Gaussian support derived from primitive scale and orientation. The second branch reorders spatially organized groups according to feature-semantic affinity and adjusts local features using geometry-weighted semantic differences. The resulting sequences are processed by separate Mamba modules, and their features are fused through a support-aware mechanism that incorporates local feature discrepancies arising from the distinct scanning paths. Experiments on nuScenes-SurroundOcc and SSCBench-KITTI-360 demonstrate consistent improvements over GaussianFormer and GaussianFormer-2 in both IoU and mIoU.
