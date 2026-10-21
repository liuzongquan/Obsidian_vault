---
title: "Manifold Prior Guided Deep Unfolding for Hyperspectral Image Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27874"
tags: ["高光谱重建", "深度展开", "Mamba"]
---

# Manifold Prior Guided Deep Unfolding for Hyperspectral Image Reconstruction

提出流形先验引导深度展开框架，改进高光谱图像重建的光谱自适应与空间光谱建模。

[阅读原文](https://arxiv.org/abs/2610.27874)

## 内容

arXiv:2610.27874v1 Announce Type: new
Abstract: Hyperspectral Image (HSI) reconstruction has made substantial progress with the deep unfolding framework by decomposing the problem into a projection module and a denoiser module. Nevertheless, existing methods still exhibit limitations of insufficient matching with HSI data. The issues lie in two aspects: 1) the data-consistency projection module applies a fixed gradient descent step while ignoring the spectral content adaptivity of HSI; 2) the denoiser module either suffers from high computational complexity or is limited to the local receptive field, failing to efficiently capture the global spatial-spectral dependencies. In this paper, we propose a deep unfolding framework centered on a two-stage manifold learning strategy to obtain a degradation-free structural prior, which is then strategically injected into both the projection and denoiser modules. In the data-consistency projection, a prior-guided spectral weight mechanism is introduced to adaptively modulate the weight of spectral band. In the denoiser module, a manifold-guided Mamba is proposed to achieve the structure-aware extraction of spatial-spectral features through prior modulation. Quantitative and visual comparisons on synthetic and real-world datasets show that the proposed method significantly outperforms existing state-of-the-art approaches, while maintaining the structural interpretability of the unfolding framework. The code is available at https://github.com/SqLiu67/MPG-DU.
