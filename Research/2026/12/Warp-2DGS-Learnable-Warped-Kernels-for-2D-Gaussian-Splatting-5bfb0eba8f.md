---
title: "Warp-2DGS: Learnable Warped Kernels for 2D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40152"
tags: ["Warp-2DGS", "可变形核", "2DGS"]
---

# Warp-2DGS: Learnable Warped Kernels for 2D Gaussian Splatting

提出Warp-2DGS，为2D高斯加可学习坐标重映射，抑制Gibbs伪影并提升PSNR。

[阅读原文](https://arxiv.org/abs/2611.40152)

## 内容

arXiv:2611.40152v1 Announce Type: new
Abstract: 2D Gaussian Splatting (2DGS) builds on 3DGS with planar Gaussian primitives that improve surface reconstruction and geometric fidelity. However, the smooth falloff of Gaussian kernels limits the reconstruction of high-frequency shape signals, over-smoothing edges and fine geometric detail. Prior works replace the kernel function, yet our systematic evaluation on signal fitting shows that all existing kernels suffer from the Gibbs phenomenon, producing oscillatory artifacts near sharp discontinuities. We therefore make the kernel deformable instead of replacing it. Warp-2DGS augments each Gaussian surfel with a learnable, monotonic coordinate remapping in its local tangent plane. With one free control point per axis (four parameters per primitive), the remapping yields asymmetric radial profiles that capture sharp edges and irregular structures symmetric kernels cannot represent. It preserves the differentiable rasterization pipeline of 2DGS with moderate training overhead and is optimized end-to-end through the rendering loss alone. Experiments on Mip-NeRF 360 and Tanks & Temples show that our method suppresses Gibbs artifacts at sharp boundaries and achieves the best PSNR among 2DGS-based approaches, with consistent gains over 2DGS in PSNR, SSIM, and LPIPS. The advantage holds across all primitive budgets, at comparable or fewer Gaussians. Boundary PSNR improves over 2DGS at every dilation radius, and our method retains the mesh quality of 2DGS. Project page: https://matt-v50.github.io/Warp-2DGS/
