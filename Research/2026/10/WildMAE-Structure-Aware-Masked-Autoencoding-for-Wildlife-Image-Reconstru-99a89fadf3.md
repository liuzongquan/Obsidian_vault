---
title: "WildMAE: Structure-Aware Masked Autoencoding for Wildlife Image Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28590"
tags: ["WildMAE", "掩码自编码", "野生动物"]
---

# WildMAE: Structure-Aware Masked Autoencoding for Wildlife Image Reconstruction

WildMAE在MAE解码端加入结构细化与跨注意力，改善野生动物图像重建。

[阅读原文](https://arxiv.org/abs/2610.28590)

## 内容

arXiv:2610.28590v1 Announce Type: new
Abstract: Camera-trap imagery presents substantial variation in animal appearance, illumination, background clutter, and visual degradation. Masked autoencoders (MAEs) offer a label-free framework for modeling such data through reconstruction of randomly hidden image patches. We present WildMAE, a decoder-side extension of MAE that combines local structure-aware refinement with masked-to-visible cross-attention. A zero-gated convolutional residual path introduces a two-dimensional neighborhood prior, while gated cross-attention allows masked positions to retrieve contextual information from visible-position features without replacing the original Transformer decoder. The associated training recipe progressively introduces normalized-pixel, Sobel-edge, and perceptual objectives. In the original Snapshot Serengeti study, covering 4,744 test images at 75% masking, the reported reconstruction scores were 27.90 versus 24.33 dB PSNR, 0.840 versus 0.780 SSIM, and 0.160 versus 0.320 LPIPS for WildMAE and vanilla MAE, respectively. Additional historical records document favorable average differences under four synthetic degradation conditions and describe component variants. We present the method, experimental observations, and their scope together: the retained metrics are historical protocol-dependent results, rather than a newly reproduced, harmonized comparison or a validation of restoration from genuinely unavailable pixels. WildMAE provides a practical architectural case study for combining global token mixing with spatial and targeted contextual refinement in wildlife masked-image modeling.
