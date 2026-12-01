---
title: "CRISP: Fixing Flying Pixels in Latent LiDAR Generation via Diffusion Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11376"
tags: ["CRISP", "LiDAR生成", "扩散解码"]
---

# CRISP: Fixing Flying Pixels in Latent LiDAR Generation via Diffusion Decoding

提出像素空间扩散解码器CRISP，替换潜空间LiDAR管线解码器后在多个数据集上使FSVD/FPVD平均降低50.4%。

[阅读原文](https://arxiv.org/abs/2610.11376)

## 内容

arXiv:2610.11376v4 Announce Type: replace-cross
Abstract: Latent LiDAR pipelines suffer from flying pixels: convolutional VAEs blur sharp radial depth discontinuities, yielding edge depths that back-project to points floating between surfaces. We identify this as a major, directly correctable decoder bottleneck and introduce CRISP: a pixel-space diffusion decoder with a backbone-agnostic latent adapter, DiT-based denoiser, and support mask predictor. CRISP replaces video-VAE and LiDAR-native decoders alike while keeping the encoder and latent generator fixed. Across KITTI-360, SemanticKITTI, and nuScenes, replacing only the decoder reduces FSVD/FPVD by 50.4% on average across frozen backbones; for generic video VAEs, the reductions reach 71%/74%. On the LiDAR-native LiDM backbone, FRID drops by 71%, with the largest gains at depth discontinuities. In a pretrained LiDM world model, the same zero-shot replacement improves FSVD by 15.5%, narrowing the sim-to-real gap. Code and checkpoints will be released at https://andrea25512.github.io/CRISP/.
