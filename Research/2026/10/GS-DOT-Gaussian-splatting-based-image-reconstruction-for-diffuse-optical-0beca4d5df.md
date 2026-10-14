---
title: "GS-DOT: Gaussian splatting-based image reconstruction for diffuse optical tomography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.23675"
tags: ["GS-DOT", "高斯泼溅", "光断层成像"]
---

# GS-DOT: Gaussian splatting-based image reconstruction for diffuse optical tomography

GS-DOT首次将高斯泼溅用于光子扩散体制，重建吸收系数图并大幅降低内存。

[阅读原文](https://arxiv.org/abs/2604.23675)

## 内容

arXiv:2604.23675v2 Announce Type: replace-cross
Abstract: This work presents GS-DOT, a novel image reconstruction framework based on Gaussian Splatting (GS) for diffuse optical tomography (DOT). Inspired by GS for rendering applications, absorption coefficients are represented as a sparse sum of anisotropic Gaussian primitives optimized to fit measured time-resolved point-spread functions through analytic gradients and Adam optimization. This is the first adaptation of GS algorithms in the photon diffusion regime, where the ray transport function is replaced by the diffusion functions to enable accurate modeling of light transport in highly scattering media. Validation on synthetic tissue models demonstrate high accuracy in localization and quantification of reconstructed absorption maps for both clean and noisy signals. GS-DOT has demonstrated high robustness to noise and showed a huge reduction in memory demand.
