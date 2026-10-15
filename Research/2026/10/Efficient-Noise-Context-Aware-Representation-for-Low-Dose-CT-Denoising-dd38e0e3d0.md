---
title: "Efficient Noise Context-Aware Representation for Low-Dose CT Denoising"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.10343"
tags: ["ENCORE", "低剂量CT", "去噪"]
---

# Efficient Noise Context-Aware Representation for Low-Dose CT Denoising

论文提出ENCORE框架，利用CT噪声功率与相关上下文引导去噪，并通过FlyingConv自适应卷积提升低剂量CT去噪质量与效率。

[阅读原文](https://arxiv.org/abs/2608.10343)

## 内容

arXiv:2608.10343v2 Announce Type: replace
Abstract: While deep learning-based denoising has become widely adopted in low-dose CT, conventional models use generic architectures designed for natural images, failing to account for non-stationary and spatially correlated CT noise characteristics. To address this, we propose an Efficient Noise COntext-aware REpresentation (ENCORE) framework that explicitly leverages CT noise characteristics and anatomical features. First, we reformulate the noise synthesis procedure based on a realistic noise distribution beyond the conventional Gaussian approximation, establishing a rigorous foundation for training pair generation. Next, we extract local noise power and correlation contexts to guide the denoising process. To fully leverage the potential of noise context, we propose a FlyingConv module, which adaptively changes convolution weights for each local image region. Notably, our approach demonstrates substantial gains in both denoising quality and computational efficiency. Furthermore, manipulating the intensity of the noise context maps at inference time enables zero-shot conditional denoising, allowing for dynamic control over the output image texture. The entire pipeline is available at https://github.com/minwoo-yu/ENCORE.git
