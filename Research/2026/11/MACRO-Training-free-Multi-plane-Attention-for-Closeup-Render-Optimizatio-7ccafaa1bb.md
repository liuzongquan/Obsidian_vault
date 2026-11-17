---
title: "MACRO: Training-free Multi-plane Attention for Closeup Render Optimization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.03875"
tags: ["MACRO", "3DGS特写", "免训练"]
---

# MACRO: Training-free Multi-plane Attention for Closeup Render Optimization

提出免训练多平面注意力方法MACRO，通过深度分层与尺度匹配参考图解决3DGS特写渲染的尺度失配问题。

[阅读原文](https://arxiv.org/abs/2607.03875)

## 内容

arXiv:2607.03875v2 Announce Type: replace
Abstract: Close-up rendering, zooming into a scene well beyond any training camera, is important for virtual production and interactive 3D content, yet remains an open challenge. 3D Gaussian splatting (3DGS) enables high-fidelity, real-time novel view synthesis, but its rendering quality degrades at close range. Recent diffusion-based methods that enhance the rendering by conditioning on reference images from the training set produce significant artifacts in this setting. We analyze this failure and identify its root cause: the scale gap between the close-up and reference views. We show that the features in reference-conditioned enhancement models are not scale-invariant, causing cross-view attention to retrieve incorrect correspondences when the same content appears at different scales, and that this mismatch cannot be corrected in latent space because the VAE encoder is not scale-equivariant. Building on this analysis we introduce MACRO, Multi-plane Attention for Closeup Render Optimization, a training-free method for high-quality close-up novel view synthesis from 3DGS. MACRO resolves the scale gap by leveraging the scene's known 3D structure: it decomposes the close-up into depth planes, crops and resizes references in image space to match the scale of each plane before encoding, and applies a depth-aware attention mask so each token attends only to scale-matched references. The method requires no architectural changes or additional training. We further contribute two new close-up novel view synthesis benchmarks, the first standardized evaluation protocol for this setting, and demonstrate state-of-the-art results on both, outperforming existing 3DGS and diffusion-based methods on both reconstruction and perceptual metrics. Project page: https://nitzanhod.github.io/MACRO
