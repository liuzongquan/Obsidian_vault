---
title: "L2P-DMD: Latent-Space Supervision for Distilling Few-Step Pixel Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35112"
tags: ["L2P-DMD", "扩散蒸馏", "少步生成"]
---

# L2P-DMD: Latent-Space Supervision for Distilling Few-Step Pixel Diffusion

提出L2P-DMD用潜空间教师与冻结编码器监督像素学生，单步FID改善24%，收敛快约2倍。

[阅读原文](https://arxiv.org/abs/2611.35112)

## 内容

arXiv:2611.35112v1 Announce Type: new
Abstract: Few-step diffusion models enable efficient image generation, but their quality depends on distribution matching. On ImageNet-256, we find that pixel-space DMD supervision for few-step pixel generators converges more slowly and yields a higher best FID than latent-space supervision. We therefore introduce Latent-to-Pixel Distribution Matching Distillation (L2P-DMD), which uses a latent teacher and online latent critic to supervise a pixel student through a frozen encoder. L2P-DMD improves one-step FID by 24% and converges about 2x faster than pixel matching. At 1024 x 1024, FLUX.2 9B supervision improves a four-step AsymFLUX pixel student over pixel matching on HPSv3 and DPG-Bench. Finally, L2P-DMD transfers FLUX.3 supervision across VAEs and architectures to a 0.39B four-step DreamLite pixel U-Net, reaching 14.77 HPSv3 and 85.07 DPG-Bench, with absolute gains of 4.51 and 0.47 over the official four-step latent DreamLite Mobile.
