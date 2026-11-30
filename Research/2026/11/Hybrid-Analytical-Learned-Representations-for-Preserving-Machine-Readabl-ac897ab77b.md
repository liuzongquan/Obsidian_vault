---
title: "Hybrid Analytical-Learned Representations for Preserving Machine-Readable Patterns in Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.17012"
tags: ["3DGS", "基准标记", "可解码性"]
---

# Hybrid Analytical-Learned Representations for Preserving Machine-Readable Patterns in Gaussian Splatting

提出混合解析-学习重建框架，用解析高斯替换基准标记图元，显著提升3DGS场景中标记的可解码性。

[阅读原文](https://arxiv.org/abs/2508.17012)

## 内容

arXiv:2508.17012v2 Announce Type: replace
Abstract: 3D Gaussian Splatting (3DGS) represents scenes as collections of anisotropic Gaussian primitives optimized end-to-end via differentiable rasterization, achieving photorealistic quality with real-time rendering performance. However, the inherently smooth nature of Gaussian kernels makes them poorly suited to high-frequency binary structures such as fiducial markers and QR codes, which standard gradient-based optimization consistently blurs beyond machine readability. We propose a hybrid analytical-learned reconstruction framework that addresses this fundamental limitation of Gaussian-based scene representations. Our method detects fiducial markers in the input imagery and replaces their learned primitives with analytically constructed Gaussians derived from a minimum rectilinear partition and exponential tiling scheme, while the remainder of the scene retains its standard learned representation. A lightweight appearance transfer step adapts marker colours to scene illumination using k-means clustering of the surrounding learned Gaussians, avoiding further iterative optimization. Experiments on real-world indoor and outdoor scenes show that our approach dramatically improves marker decodability, measured by a novel cosine-weighted readability metric, over standard 3DGS, 2DGS, and texture-augmented baselines, while maintaining competitive image quality and reducing primitive count. These results demonstrate a practical path toward simulation-ready scene reconstructions that preserve the functional semantics required by downstream robotic localization, autonomous navigation, and warehouse logistics systems.
