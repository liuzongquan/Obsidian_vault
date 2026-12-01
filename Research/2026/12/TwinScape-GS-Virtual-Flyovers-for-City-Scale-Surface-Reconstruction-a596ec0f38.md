---
title: "TwinScape-GS: Virtual Flyovers for City-Scale Surface Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39665"
tags: ["TwinScape-GS", "城市重建", "虚拟航拍"]
---

# TwinScape-GS: Virtual Flyovers for City-Scale Surface Reconstruction

提出TwinScape-GS用虚拟航拍规划补足城市航拍稀疏视角，基于2DGS重建几何完整表面，优于现有城市级方法。

[阅读原文](https://arxiv.org/abs/2611.39665)

## 内容

arXiv:2611.39665v1 Announce Type: new
Abstract: Recent Gaussian Splatting-based methods have achieved high-fidelity novel view synthesis in city-scale scenes. However, recovering geometrically complete and accurate surfaces remains challenging because aerial captures are locally sparse despite being globally dense. Planned trajectories usually allow aerial capture of many local surfaces from only a limited range of directions, with insufficient constraints for reliable triangulation. Existing city-scale methods derive geometry from the captured views only; hence, their accuracy is limited by the original viewing configuration. We present TwinScape-GS, a 2D Gaussian Splatting (2DGS)-based method that reconstructs high-quality city-scale surfaces through virtual flyovers. By planning virtual cameras, TwinScape-GS combines the novel view synthesis of Gaussian Splatting with the strong prior of a stereo model to recover poorly constrained surfaces from new viewing configurations. We first design a disparity-based stereo pairing scheme to build a 2DGS city proxy from the capture alone. Over this proxy, we propose a multi-view consistency-guided virtual flyover planner that allocates virtual stereo views to the surfaces that are poorly reconstructed. Experiments on large-scale urban datasets GauU-Scene and MatrixCity demonstrate that TwinScape-GS achieves superior reconstruction performance compared to state-of-the-art approaches. We will release code, weights, and results.
