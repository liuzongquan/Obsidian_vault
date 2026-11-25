---
title: "Denoising Diffusion with Progressive Posterior Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31558"
tags: ["扩散后验采样", "逆问题", "流形投影"]
---

# Denoising Diffusion with Progressive Posterior Sampling

提出渐进后验采样PPS，自动估计测量噪声方差并免SVD，在FFHQ与ImageNet四个复原任务上取得有竞争力的重建与感知质量。

[阅读原文](https://arxiv.org/abs/2611.31558)

## 内容

arXiv:2611.31558v1 Announce Type: cross
Abstract: Diffusion models provide effective generative priors for solving noisy linear inverse problems. However, existing posterior sampling methods may require singular value decomposition (SVD) of the measurement operator or prior knowledge of the measurement noise variance, while guidance based on local gradients provides only a limited view of posterior geometry. We propose progressive posterior sampling (PPS) with manifold projection, which automatically estimates the measurement noise variance and avoids SVD. During reverse diffusion, PPS constructs a Gaussian approximation to the posterior distribution in closed form and guides a sample drawn from the local prior toward the approximate posterior mean. We then project the guided sample onto a spherical level set that approximates the local noisy image manifold, promoting consistency with the local geometry of the diffusion prior. Experiments on FFHQ and ImageNet across four restoration tasks and three measurement noise levels demonstrate competitive reconstruction accuracy and perceptual quality by PPS.
