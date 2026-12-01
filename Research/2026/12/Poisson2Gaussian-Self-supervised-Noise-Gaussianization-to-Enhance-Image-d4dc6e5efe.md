---
title: "Poisson2Gaussian: Self-supervised Noise Gaussianization to Enhance Image Denoising"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.23098"
tags: ["P2G", "图像去噪", "泊松噪声"]
---

# Poisson2Gaussian: Self-supervised Noise Gaussianization to Enhance Image Denoising

提出可逆流变换P2G，将泊松噪声联合分布高斯化并结合自监督匹配，在多个去噪基准最多提升0.80dB。

[阅读原文](https://arxiv.org/abs/2606.23098)

## 内容

arXiv:2606.23098v2 Announce Type: replace
Abstract: The quantum nature of light gives rise to Poisson shot noise, a fundamental source of noise in photography, microscopy, and astronomy. Our controlled experiments reveal that denoising performance remains sensitive to noise distributions even under matched noise strength and in-domain self-supervised training. Motivated by this finding, we propose Poisson2Gaussian (P2G), a learnable transformation that uses an invertible flow to reshape the joint distribution of estimated noise toward i.i.d. Gaussian noise. However, Gaussian likelihood alone cannot determine the denoising utility of a transformation, as identical likelihoods can yield different restoration outcomes. We therefore introduce a self-supervised framework that combines likelihood-based Gaussianization with denoising-oriented matching and alternating optimization. For independent, conditionally unbiased noisy pairs, the expected matching loss differs from supervised MSE by a model-independent constant, while approximate pairs enable training from a single noisy image. P2G improves denoising on FMDD, W2S, and SIDD RAW and sRGB, outperforming paired-noisy self-supervised baselines on FMDD by up to 0.80dB. Consistent gains across UNet and NAFNet further demonstrate its effectiveness with different denoiser architectures. Code will be publicly available.
