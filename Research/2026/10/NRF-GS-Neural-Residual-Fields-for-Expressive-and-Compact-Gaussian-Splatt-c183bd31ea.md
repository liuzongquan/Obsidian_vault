---
title: "NRF-GS: Neural Residual Fields for Expressive and Compact Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.37115"
tags: ["NRF-GS", "高斯泼溅", "神经残差场"]
---

# NRF-GS: Neural Residual Fields for Expressive and Compact Gaussian Splatting

提出NRF-GS用共享神经残差场替代逐泼溅球谐，减少最多50%高斯数量并改善镜面细节。

[阅读原文](https://arxiv.org/abs/2609.37115)

## 内容

arXiv:2609.37115v2 Announce Type: replace
Abstract: We revisit the role of appearance modeling in 3D Gaussian Splatting (3DGS) and show that limited expressiveness in view-dependent reflectance is a key driver of representation redundancy. In standard 3DGS, low-order spherical harmonics (SH) are used, restricting the splats' ability to model high-frequency directional effects, which is typically compensated by increasing the number of splats. We propose \emph{NRF-GS: Neural Residual Fields for Gaussian Splatting}, a hybrid representation that replaces per-splat SH-bases with a shared neural residual field. Each Gaussian encodes a compact set of appearance features and a lambertian base color, while a lightweight \emph{global scene-level MLP} predicts view-dependent residuals conditioned on viewing direction, distance, and per-splat features. This formulation enhances directional reflectance modeling by combining diffuse per-splat reflectance representations with a shared global function for high-frequency details, enabling both higher expressiveness and parameter sharing across splats. Our key insight is that by accurately capturing high-frequency directional reflectance, especially in specular regions, the GS-representation becomes more expressive, reducing the need for geometrically redundant splats. As a result, NRF-GS achieves comparable or better rendering quality while reducing the number of Gaussians by up to 50\%, and produces visibly improved specular and high-frequency details.
