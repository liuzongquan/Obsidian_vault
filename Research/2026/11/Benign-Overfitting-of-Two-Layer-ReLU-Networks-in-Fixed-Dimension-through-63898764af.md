---
title: "Benign Overfitting of Two-Layer ReLU Networks in Fixed Dimension through Localized Initialization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.11621"
tags: ["良性过拟合", "ReLU网络", "梯度流"]
---

# Benign Overfitting of Two-Layer ReLU Networks in Fixed Dimension through Localized Initialization

证明固定维度两层ReLU网络在局部化初始化下经梯度流训练可呈现良性过拟合。

[阅读原文](https://arxiv.org/abs/2505.11621)

## 内容

arXiv:2505.11621v2 Announce Type: replace-cross
Abstract: Benign overfitting occurs when a model fits noisy training data exactly and still generalizes well. We establish this behavior for finite-width two-layer networks with the standard ReLU activation, trained by gradient flow in fixed dimension. Our data-independent initialization combines Gaussian weights with neurons initially active only on shrinking spherical caps. For uniform spherical inputs and any fixed bounded conditional response law, training and excess risks vanish in probability uniformly over all sufficiently late times. The parameters also converge, with probability tending to one, to an interpolating limit whose excess risk vanishes in probability. We use one schedule depending only on sample size and dimension. Our proof connects the network to a kernel flow whose limit combines ridge regression with localized spikes that fit the training residuals. We give explicit sample-size, width and training-time bounds.
