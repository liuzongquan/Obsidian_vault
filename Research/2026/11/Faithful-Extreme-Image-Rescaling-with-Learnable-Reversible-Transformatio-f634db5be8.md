---
title: "Faithful Extreme Image Rescaling with Learnable Reversible Transformation and Semantic Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.00605"
tags: ["FaithEIR", "极端图像缩放", "可逆变换"]
---

# Faithful Extreme Image Rescaling with Learnable Reversible Transformation and Semantic Priors

提出基于可逆变换与自适应细节先验的扩散式极端图像缩放框架，支持16倍以上缩放。

[阅读原文](https://arxiv.org/abs/2605.00605)

## 内容

arXiv:2605.00605v2 Announce Type: replace
Abstract: Most recent extreme rescaling methods struggle to preserve semantically consistent structures and produce realistic details, due to the severely ill-posed nature of low- to high-resolution mapping under scaling factors of $16\times$ or higher. To alleviate the above problems, we propose FaithEIR, a diffusion-based framework for extreme image rescaling. Inspired by singular value decomposition, we develop learnable reversible transformation that enables invertible downscaling and upscaling in the latent space. To compensate for information loss due to quantization, we propose an adaptive detail prior, a high-frequency dictionary that captures the empirical average of commonly occurring structures in the training data. Finally, we design a lightweight pixel semantic embedder to provide semantic conditioning for the pretrained diffusion model. We present extensive experimental results demonstrating that our FaithEIR consistently outperforms state-of-the-art methods, achieving superior reconstruction fidelity and perceptual quality. Our code, model weights, and detailed results are released at https://github.com/cshw2021/FaithEIR.
