---
title: "Consistency Regularised Gradient Flows for Inverse Problems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07907"
tags: ["梯度流", "逆问题", "潜扩散"]
---

# Consistency Regularised Gradient Flows for Inverse Problems

提出欧氏-Wasserstein-2梯度流框架，联合后验采样与提示优化，实现低NFE且免反传的潜扩散逆问题求解。

[阅读原文](https://arxiv.org/abs/2605.07907)

## 内容

arXiv:2605.07907v2 Announce Type: replace-cross
Abstract: Vision-Language Latent Diffusion Models (LDMs) (Rombach et al., 2022) provide powerful generative priors for inverse problems. However, existing LDM-based inverse solvers typically require a large number of neural function evaluations (NFEs) and backpropagation through large pretrained components, leading to substantial computational costs and, in some cases, degraded reconstruction quality. We propose a unified Euclidean-Wasserstein-2 gradient-flow framework that jointly performs posterior sampling and prompt optimization in the latent space through a single flow that aligns the prior and posterior with the observed data. Combined with few-step latent text-to-image models, this formulation enables low-NFE inference without backpropagation through autoencoders. Experiments across several canonical imaging inverse problems show that our method achieves state-of-the-art performance with significantly reduced computational cost.
