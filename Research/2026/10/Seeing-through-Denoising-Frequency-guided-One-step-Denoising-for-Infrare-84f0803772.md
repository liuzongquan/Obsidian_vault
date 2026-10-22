---
title: "Seeing through Denoising: Frequency-guided One-step Denoising for Infrared Small Target Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29361"
tags: ["DiffIRSTD", "红外小目标", "扩散模型"]
---

# Seeing through Denoising: Frequency-guided One-step Denoising for Infrared Small Target Detection

将红外小目标检测重构为背景重建，用一步去噪扩散与频域感知损失，在三个基准达最优。

[阅读原文](https://arxiv.org/abs/2610.29361)

## 内容

arXiv:2610.29361v1 Announce Type: new
Abstract: Infrared small target detection (IRSTD) is a challenging task due to the extremely small size of targets, low signal-to-noise ratios, and heavy background clutter in infrared imagery. While the progress of deep learning has advanced this field, existing methods primarily adopt discriminative paradigms that directly map images to target masks, overlooking the potential of generative modeling. In this paper, we propose DiffIRSTD, a novel generative framework that reformulates infrared small target detection as a background reconstruction problem. Instead of explicitly predicting target regions, we reinterpret small targets as noise-like signals and leverage a diffusion-based model to recover a clean, target-free background from a perturbed input image. The residual between the reconstructed background and the original image is then exploited to highlight candidate target regions, providing explicit cues for subsequent detection. To address the computational cost typically associated with diffusion sampling, we introduce a one-step denoising strategy that enables efficient background reconstruction while maintaining practical inference speed. Furthermore, we present a frequency-guided perception loss to preserve high-frequency background details and focus more on the reconstruction quality of target regions. More importantly, our DiffIRSTD operates as a plug-and-play framework, compatible with existing IRSTD models without increasing the computational complexity of detectors. Extensive experiments on IRSTD-1K, NUAA-SIRST, and NUDT-SIRST datasets demonstrate the superiority of our method, achieving state-of-the-art performance across three benchmarks.
