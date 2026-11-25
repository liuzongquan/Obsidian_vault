---
title: "PLANING: A Loosely Coupled Triangle-Gaussian Framework for Streaming 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.22046"
tags: ["PLANING", "流式重建", "三角高斯耦合"]
---

# PLANING: A Loosely Coupled Triangle-Gaussian Framework for Streaming 3D Reconstruction

提出三角-高斯松耦合的流式重建框架，在线重建质量超PGSR与ARTDECO，速度比离线2DGS快5倍以上。

[阅读原文](https://arxiv.org/abs/2601.22046)

## 内容

arXiv:2601.22046v5 Announce Type: replace
Abstract: Streaming reconstruction from monocular image sequences remains challenging, as existing methods typically favor either high-quality rendering or accurate geometry, but rarely both. We present PLANING, an efficient on-the-fly reconstruction framework built on a hybrid representation that loosely couples explicit geometric primitives with neural Gaussians, enabling geometry and appearance to be modeled in a decoupled manner. This decoupling supports an online initialization and optimization strategy that separates geometry and appearance updates, yielding stable streaming reconstruction with substantially reduced structural redundancy. Despite operating online, PLANING improves dense mesh Chamfer-L2 by 18.52% over the offline baseline PGSR, surpasses the streaming baseline ARTDECO by 1.31 dB in PSNR on average across the six evaluated datasets, and reconstructs ScanNetV2 scenes in 2.1 minutes, over 5x faster than offline 2D Gaussian Splatting while matching per-scene optimization quality. Beyond reconstruction quality, the structural clarity and computational efficiency of PLANING make it well suited for a broad range of downstream applications, such as enabling large-scale scene modeling and simulation-ready environments for embodied AI. Project page: https://city-super.github.io/PLANING/
