---
title: "WaiT for the Signal: Simple Frequency-Aware Flow-Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.28760"
tags: ["WaiT", "小波", "FID 1.3"]
---

# WaiT for the Signal: Simple Frequency-Aware Flow-Matching

提出WaiT小波感知图像Transformer，高频带待粗结构成形后参与流匹配，ImageNet 512像素空间FID 1.3。

[阅读原文](https://arxiv.org/abs/2607.28760)

## 内容

arXiv:2607.28760v2 Announce Type: replace-cross
Abstract: As image generation models scale to ever higher resolutions, global coherence, local detail, and texture fidelity become critical axes for generation quality. However, standard flow matching treats all spatial frequencies uniformly, ignoring the natural frequency hierarchy where high-frequency bands become indistinguishable from pure noise far earlier than coarse structures. We introduce WaiT, a Wavelet-aware image Transformer that decomposes generation into coarse and fine bands via lossless wavelets. True to its name, the high-frequency bands wait for the signal: staying pure noise until coarse structure has emerged, then joining the flow for joint refinement. Since standard FID discards fine-grained detail through aggressive downsampling, we introduce a more stringent three-axis evaluation protocol to assess quality at native resolution. On ImageNet 512x512, WaiT achieves a pixel-space FID of 1.43 and is Pareto-optimal across all three axes, reducing sampling compute by up to 50%. With our largest 2B model, we set a new state-of-the-art FID of 1.3 for pixel-space models on ImageNet 512 resolution. Our formulation outperforms even the strongest latent-space models on texture fidelity, and scales seamlessly to high-resolution OpenImages and to video generation, achieving a state-of-the-art FVD of 0.84 on Kinetics-600 with no algorithmic modifications.
