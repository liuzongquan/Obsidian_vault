---
title: "Efficient Covariance-Aware Vicinal Latent Diffusion for Continuous Conditional Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39277"
tags: ["CAViLD", "连续条件", "潜扩散"]
---

# Efficient Covariance-Aware Vicinal Latent Diffusion for Continuous Conditional Image Generation

提出CAViLD潜扩散框架，用协方差感知蒸馏实现连续条件图像生成。

[阅读原文](https://arxiv.org/abs/2610.39277)

## 内容

arXiv:2610.39277v1 Announce Type: new
Abstract: Continuous Conditional Generative Modeling (CCGM) aims to synthesize high-dimensional data conditioned on continuously valued scalar labels. However, existing continuous diffusion models face severe data sparsity under imbalanced and long-tailed label distributions, which can lead to visual artifacts and condition inconsistency. Moreover, inference-time classifier-free guidance and dense pixel-space integration introduce substantial sampling overhead, limiting practical deployment. To address these challenges, we propose CAViLD, an efficient latent diffusion framework for continuous conditional generation. CAViLD first constructs a purified condition-aware latent space through density-adaptive vicinal learning, auxiliary semantic regularization, and NIQE-guided negative data augmentation. It then internalizes the conditional guidance direction through an EMA teacher, enabling single-branch conditional inference, and introduces covariance-aware progressive distillation for label-dependent probability-flow ODEs, supporting sampling down to four NFEs. Experiments on RC-49, UTKFace, and Steering Angle demonstrate a favorable trade-off among generation fidelity, continuous condition consistency, and sampling efficiency.
