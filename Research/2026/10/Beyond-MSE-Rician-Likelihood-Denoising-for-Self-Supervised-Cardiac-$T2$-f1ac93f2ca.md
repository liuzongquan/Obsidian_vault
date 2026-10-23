---
title: "Beyond MSE: Rician Likelihood Denoising for Self-Supervised Cardiac $T2$ and $T1\\rho$ MRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.31777"
tags: ["Rician去噪", "心脏MRI", "自监督"]
---

# Beyond MSE: Rician Likelihood Denoising for Self-Supervised Cardiac $T2$ and $T1\rho$ MRI

指出MSE盲点去噪不适用于MR幅值图像，改以Rician噪声模型下的最大似然自监督去噪，消除参数图偏差。

[阅读原文](https://arxiv.org/abs/2609.31777)

## 内容

arXiv:2609.31777v2 Announce Type: replace-cross
Abstract: Magnetic resonance imaging involves an inherent trade-off among spatial resolution, acquisition time, and noise. This trade-off contributes to long scan times and high cost. Deep learning has improved image denoising, but cardiac MRI remains difficult because high-resolution, rapid acquisitions generally lack corresponding low-noise ground truth. Self-supervised denoising offers a potential solution by learning from noisy image pairs or even single noisy acquisitions. However, we show that Noise2Void-style blind-spot denoising, which uses a mean squared error (MSE) loss and assumes zero-mean, independent and identically distributed (i.i.d.) noise, is poorly suited to MR magnitude images. When applied to short-axis $T2$-weighted and $T1\rho$-weighted cardiac MRI with synthetic Rician noise, it produces biased denoised images and biased parametric maps of $T2$ and $T1\rho$. To address this limitation, we formulate self-supervised denoising as maximum likelihood estimation under a known Rician noise model. This yields unbiased denoisers that are competitive with supervised baselines.
