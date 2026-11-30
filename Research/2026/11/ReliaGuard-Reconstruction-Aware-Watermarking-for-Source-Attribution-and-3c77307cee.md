---
title: "ReliaGuard: Reconstruction-Aware Watermarking for Source Attribution and Blind Edit Localization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.16368"
tags: ["ReliaGuard", "图像水印", "篡改定位"]
---

# ReliaGuard: Reconstruction-Aware Watermarking for Source Attribution and Blind Edit Localization

提出重建感知水印框架ReliaGuard，联合来源归属与盲编辑定位，在完整编辑输出上IoU达85.61%，标识位准确率100%。

[阅读原文](https://arxiv.org/abs/2611.16368)

## 内容

arXiv:2611.16368v3 Announce Type: replace-cross
Abstract: Proactive image watermarking plays a vital role in safeguarding visual content against unauthorized generative editing by jointly enabling source attribution and tamper localization. However, latent diffusion editors frequently reconstruct unedited background regions outside the target mask, weakening spatial watermark evidence even when the source identifier remains recoverable. This creates a pervasive background reconstruction ambiguity in blind localization, where attenuated responses can stem from either intended edits or incidental background regeneration. To resolve this ambiguity, we propose ReliaGuard, a reconstruction-aware watermarking framework that coordinates reconstruction-stable evidence writing with coarse-to-fine blind reading. On the writing side, ReliaGuard aligns keyed spatial responses across both the protected image and its autoencoder reconstruction while preserving a frozen source-attribution channel under a quantization-aware distortion bound. On the reading side, a unified blind reader first refines a base localization map using image context and background priors, and then fuses native-resolution detail with multiscale representations under paired propagation training, requiring no reference image at inference. Extensive experiments across three image domains show that ReliaGuard achieves 85.61% IoU on complete editing outputs and 94.90% on locally spliced outputs at low background false-positive rates, outperforming the strongest baseline by 45.02 percentage points on complete outputs while achieving 100% decoded identifier-bit accuracy. Across seven image-processing families, it maintains 81.01% and 86.49% localization IoU alongside strong identifier recovery, demonstrating a practical solution for joint attribution and blind edit localization under generative editing.
