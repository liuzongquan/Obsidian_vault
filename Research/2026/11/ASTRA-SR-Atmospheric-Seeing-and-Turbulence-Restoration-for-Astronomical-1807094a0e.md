---
title: "ASTRA-SR: Atmospheric Seeing and Turbulence Restoration for Astronomical Image Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.26731"
tags: ["天文图像", "湍流复原", "超分辨率"]
---

# ASTRA-SR: Atmospheric Seeing and Turbulence Restoration for Astronomical Image Super-Resolution

提出盲单帧复原框架ASTRA-SR，用物理仿真合成训练数据，前景PSNR较最强基线提升0.49dB。

[阅读原文](https://arxiv.org/abs/2609.26731)

## 内容

arXiv:2609.26731v2 Announce Type: replace
Abstract: Ground-based planetary imaging suffers from atmospheric turbulence, sensor noise, and limited sampling, making restoration a joint denoising, deblurring, and super-resolution problem. We present ASTRA-SR, a blind single-frame restoration framework trained on a physics-grounded synthetic dataset. High-dynamic-range spacecraft RAW observations serve as clean sources, and paired LR inputs are synthesized using measured layer-integrated turbulence strengths, propagated moving phase screens, exposure-averaged spatially varying PSFs, and sensor noise.ASTRA-SR first estimates a noise-suppressed but blur-retaining LR image, then restores spatial structure through multiscale processing and reconstructs HR detail with serial spatial-amplitude refinement. It yields a 0.49 dB foreground PSNR gain over the strongest baseline approaches.
