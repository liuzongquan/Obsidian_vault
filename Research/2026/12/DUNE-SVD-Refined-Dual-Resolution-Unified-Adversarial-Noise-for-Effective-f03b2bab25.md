---
title: "DUNE: SVD-Refined Dual-Resolution Unified Adversarial Noise for Effective Face-Swap Protection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03395"
tags: ["DUNE", "换脸防护", "对抗扰动"]
---

# DUNE: SVD-Refined Dual-Resolution Unified Adversarial Noise for Effective Face-Swap Protection

联合优化SVD精修全分辨率扰动与低分辨率辅助分支，在四个黑盒换脸模型上平均防护率95.1%且保真度指标最优。

[阅读原文](https://arxiv.org/abs/2608.03395)

## 内容

arXiv:2608.03395v2 Announce Type: replace
Abstract: Proactive face-swap protection must disrupt identity transfer while preserving portrait quality. We observe that later singular components of PGD perturbations are more high-frequency, and together they carry most of the perturbation's high-frequency energy. Such high-frequency noise degrades image quality, motivating selective refinement during optimization. We propose DUNE, which jointly optimizes an SVD-refined full-resolution perturbation and a bilinearly upsampled low-resolution perturbation through frozen surrogate recognizers under a shared $\ell\_\infty$ bound. SVD truncation and Gaussian smoothing (SVDG) reduce distortion, while the auxiliary branch recovers protection. Importance masking and masked total variation further regulate local appearance. Across four black-box face swappers, DUNE achieves mean protection rates of 95.1% on CelebA-HQ and 93.1% on VGGFace2, leading the compared methods while attaining the best source PSNR, SSIM, and LPIPS. Component-wise ablations and comparisons further show how each component contributes to these gains in protection and image fidelity.
