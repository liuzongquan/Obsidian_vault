---
title: "Infinite Fourier Features: A Harmonic Generalization of Fourier Feature Networks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04189"
tags: ["∞FF", "傅里叶特征", "INR"]
---

# Infinite Fourier Features: A Harmonic Generalization of Fourier Feature Networks

提出Infinite Fourier Features，用结构化无限傅里叶级数定义周期激活，在图像拟合、去噪、超分辨和SDF表示中优于传统FF网络。

[阅读原文](https://arxiv.org/abs/2612.04189)

## 内容

arXiv:2612.04189v1 Announce Type: cross
Abstract: Fourier Feature (FF) networks alleviate the frequency bias of coordinate-based neural representations by applying a single set of sine and cosine functions to a frozen random projection. We introduce Infinite Fourier Features ($\infty$FF), a generalization in which these sine and cosine functions are replaced by periodic activations defined through structured infinite Fourier series. In the neural tangent kernel regime, we show that the resulting training dynamics couple the residual spectrum at rationally related frequencies, changing the frequency bias. The coefficient sequence controls both the harmonic content of the activation and the strength of these spectral interactions. We investigate Poisson, heat, and Bessel coefficient profiles across image fitting, denoising, super-resolution, and signed-distance-function representation. Empirically, the proposed $\infty$FF variants consistently improve upon conventional FF networks and achieve competitive or superior performance compared with well-established INR architectures. We further use Poisson $\infty$FF as a drop-in replacement in modified Fourier-feature networks for physics-informed learning and 3D cardiac MRI reconstruction, while retaining the original task-specific losses and all remaining architectural components. These experiments show that the benefits of the proposed harmonic representation extend beyond standard coordinate-fitting problems to more complex architectures and training objectives.
