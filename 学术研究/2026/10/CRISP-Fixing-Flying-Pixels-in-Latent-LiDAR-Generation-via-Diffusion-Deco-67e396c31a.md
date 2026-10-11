---
title: "CRISP: Fixing Flying Pixels in Latent LiDAR Generation via Diffusion Decoding"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 76
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11376"
tags: ["CRISP", "LiDAR生成", "扩散解码"]
---

# CRISP: Fixing Flying Pixels in Latent LiDAR Generation via Diffusion Decoding

提出像素空间扩散解码器CRISP修复LiDAR飞点，跨KITTI-360等数据集平均降低FSVD/FPVD 50.5%。

[阅读原文](https://arxiv.org/abs/2610.11376)

## 内容

arXiv:2610.11376v1 Announce Type: cross
Abstract: Latent LiDAR pipelines suffer from flying pixels: convolutional VAEs blur sharp radial depth discontinuities, yielding edge depths that back-project to points floating between surfaces. We identify this as a major, directly correctable decoder bottleneck and introduce CRISP: a pixel-space diffusion decoder with a backbone-agnostic latent adapter, DiT-based denoiser, and support mask predictor. CRISP replaces video-VAE and LiDAR-native decoders alike while keeping the encoder and latent generator fixed. Across KITTI-360, SemanticKITTI, and nuScenes, replacing only the decoder reduces FSVD/FPVD by 50.5% on average across frozen backbones; for generic video VAEs, the reductions reach 71%/74%. On the LiDAR-native LiDM backbone, FRID drops by 71%, with the largest gains at depth discontinuities. In a pretrained LiDM world model, the same zero-shot replacement improves FSVD by 15.5%, narrowing the sim-to-real gap.
