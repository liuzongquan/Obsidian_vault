---
title: "RIFLE: Removal of Image Flicker-Banding via Latent Diffusion Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.24644"
tags: ["RIFLE", "频闪条纹去除", "潜扩散"]
---

# RIFLE: Removal of Image Flicker-Banding via Latent Diffusion Enhancement

首次研究屏幕拍摄频闪条纹的仿真与去除，用条纹先验估计器加掩码损失恢复细节。

[阅读原文](https://arxiv.org/abs/2509.24644)

## 内容

arXiv:2509.24644v5 Announce Type: replace
Abstract: Capturing screens is now routine in our everyday lives. But the photographs of emissive displays are often influenced by the flicker-banding (FB), which is alternating bright%u2013dark stripes that arise from temporal aliasing between a camera's rolling-shutter readout and the display's brightness modulation. Unlike moire degradation, which has been extensively studied, the FB remains underexplored despite its frequent and severe impact on readability and perceived quality. We formulate FB removal as a dedicated restoration task and introduce Removal of Image Flicker-Banding via Latent Diffusion Enhancement, RIFLE, a diffusion-based framework designed to remove FB while preserving fine details. We propose the flicker-banding prior estimator (FPE) that predicts key banding attributes and injects it into the restoration network. Additionally, Masked Loss (ML) is proposed to concentrate supervision on banded regions without sacrificing global fidelity. To overcome data scarcity, we provide a simulation pipeline that synthesizes FB in the luminance domain with stochastic jitter in banding angle, banding spacing, and banding width. Feathered boundaries and sensor noise are also applied for a more realistic simulation. For evaluation, we collect a paired real-world FB dataset with pixel-aligned banding-free references captured via long exposure. Across quantitative metrics and visual comparisons on our real-world dataset, RIFLE consistently outperforms recent image reconstruction baselines from mild to severe flicker-banding. To the best of our knowledge, it is the first work to research the simulation and removal of FB. Our work establishes a great foundation for subsequent research in both the dataset construction and the removal model design. Our dataset and code will be released soon.
