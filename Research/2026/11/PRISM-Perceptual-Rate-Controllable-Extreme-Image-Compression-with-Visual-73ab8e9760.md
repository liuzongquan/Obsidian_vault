---
title: "PRISM: Perceptual Rate-Controllable Extreme Image Compression with Visual State-Space Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33839"
tags: ["PRISM", "图像压缩", "状态空间模型"]
---

# PRISM: Perceptual Rate-Controllable Extreme Image Compression with Visual State-Space Models

提出PRISM用视觉状态空间模型实现感知率可控的极端图像压缩。

[阅读原文](https://arxiv.org/abs/2611.33839)

## 内容

arXiv:2611.33839v1 Announce Type: cross
Abstract: Generative codecs built on pretrained diffusion priors achieve high perceptual quality at ultra-low bitrates (below 0.05 bpp). However, most methods still require a separate model for each bitrate, and offer no control over the amount of detail synthesized. Their rate efficiency also depends on the entropy model, where Mamba-based state-space models (SSMs) have recently improved autoregressive context modeling. However, conventional SSM scans are not aligned with the decoding order, and each decoding pass restarts from an empty state, discarding context accumulated in previous passes. We propose PRISM, an extreme image compression method that addresses these limitations. A single model provides two continuous controls: a rate knob that traverses the rate-distortion curve and a realism knob that adjusts the level of detail synthesized. Its visual state-space (VSS) context model introduces a decode-order-aligned (DOA) scan, which predicts each latent from a state that summarizes all decoded context, and cross-tap state carry, which initializes each tap with a summary of the previous one. Experiments show that PRISM outperforms both variable-rate and fixed-rate codecs, requiring on average 22% less bitrate than the strongest baseline at equal FID while also achieving higher PSNR.
