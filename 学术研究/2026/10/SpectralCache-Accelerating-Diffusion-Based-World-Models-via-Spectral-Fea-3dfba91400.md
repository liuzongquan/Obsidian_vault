---
title: "SpectralCache: Accelerating Diffusion-Based World Models via Spectral Feature Caching"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.02660"
tags: ["谱特征缓存", "扩散世界模型", "推理加速"]
---

# SpectralCache: Accelerating Diffusion-Based World Models via Spectral Feature Caching

利用扩散特征稳定奇异子空间做无训练谱缓存，HunyuanWorld-Voyager-13B推理提速5.22倍且保持质量。

[阅读原文](https://arxiv.org/abs/2610.02660)

## 内容

arXiv:2610.02660v1 Announce Type: cross
Abstract: Diffusion-based world models enable high-quality interactive environment generation but suffer from substantial inference overhead due to repeated Transformer evaluations during denoising. Existing caching methods mainly exploit temporal redundancy at the feature or token level, leaving the underlying mathematical structure of diffusion features largely unexplored. In this work, we reveal that world-model features exhibit highly stable singular subspaces across nearby denoising steps, while their singular values follow predictable evolution patterns. Building on this observation, we propose SpectralCache, a training-free spectral caching framework that reuses stable singular subspaces and estimates only low-dimensional singular values through linear extrapolation. We further exploit the spectral consistency between neighboring full-computation features to skip selected expensive backbone evaluations via singular value scaling. Extensive experiments on representative world models demonstrate that SpectralCache consistently improves inference efficiency while preserving generation quality. On HunyuanWorld-Voyager-13B, SpectralCache achieves 5.22x acceleration while maintaining a WorldScore of 65.90 for static scenes, substantially outperforming existing training-free caching methods in inference efficiency.
