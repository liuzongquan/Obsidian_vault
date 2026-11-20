---
title: "SIDUMN: Self-Supervised Image Denoising Under Symmetric Multiplicative Noise"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22317"
tags: ["SIDUMN", "自监督去噪", "乘性噪声"]
---

# SIDUMN: Self-Supervised Image Denoising Under Symmetric Multiplicative Noise

提出均值一对称乘性噪声下的自监督去噪框架，构造对偶噪声样本训练并证明对偶平均不增大期望平方误差。

[阅读原文](https://arxiv.org/abs/2611.22317)

## 内容

arXiv:2611.22317v2 Announce Type: replace
Abstract: Self-supervised denoising is challenging when the corruption is multiplicative and signal-dependent. In this letter, we propose SIDUMN, a symmetric noisier framework for self-supervised denoising under mean-one symmetric multiplicative noise. Given noisy observations and the noise law, the method samples an independent synthetic noise factor from the same law and constructs two complementary noisier images by applying the factor and its reflection about one. The denoising network is trained to predict one noisier image from the other, and at inference the reconstructions of $K$ such antithetic pairs are averaged. We show that the population target of the training loss is the clean conditional mean minus a multiplicative cross-term. We further prove that, for any trained network, antithetic averaging never increases the expected squared error of a single noisier-input reconstruction. Numerical results validate the theoretical findings and the proposed method.
