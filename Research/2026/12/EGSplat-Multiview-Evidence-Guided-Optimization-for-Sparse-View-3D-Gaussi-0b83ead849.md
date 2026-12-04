---
title: "EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05541"
tags: ["EGSplat", "稀疏视角", "3DGS"]
---

# EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting

提出EGSplat用多视角证据引导稀疏视角3DGS优化，减少浮动伪影与几何漂移。

[阅读原文](https://arxiv.org/abs/2612.05541)

## 内容

arXiv:2612.05541v1 Announce Type: new
Abstract: Sparse-view 3D Gaussian Splatting can fit input images with primitives that appear plausible near the training trajectory but produce floaters, billboard-like structures, and geometric drift under larger viewpoint changes. We view this instability as an evidence-allocation problem: standard 3DGS applies uniform geometric update and densification rules despite differences in multiview support, particularly when limited parallax leaves primitives underconstrained. We propose EGSplat, which adapts sparse-view 3DGS optimization to the multiview evidence available to each primitive. Starting from a sparse-view geometric scaffold, we compute an Angular Support Score using scaffold-consistent visibility, pairwise parallax, and baseline-to-depth normalization. The resulting coefficient balances post-Adam photometric geometry updates with scaffold-based positional stabilization, allowing well-supported primitives to adapt while constraining weakly supported ones. This support also gates scale and rotation updates and guides splitting, cloning, and pruning. A final fixed-topology stage attenuates the opacity of weakly supported primitives using temporally smoothed support, while appearance parameters remain adaptive. Experiments on Tanks and Temples, DL3DV-10K, and Mip-NeRF 360 demonstrate improved PSNR, SSIM, and LPIPS over sparse-view 3DGS baselines, with fewer off-trajectory floaters and billboard-like artifacts.
