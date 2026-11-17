---
title: "Diffusion-based Surrogate Model for Time-varying Underwater Acoustic Channels"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.18078"
tags: ["StableUASim", "扩散模型", "水声信道"]
---

# Diffusion-based Surrogate Model for Time-varying Underwater Acoustic Channels

提出预训练条件潜扩散代理模型StableUASim，生成逼真时变水声信道并支持少样本适配。

[阅读原文](https://arxiv.org/abs/2511.18078)

## 内容

arXiv:2511.18078v3 Announce Type: replace-cross
Abstract: Accurate modeling of time-varying underwater acoustic channels is essential for the design, evaluation, and deployment of reliable underwater communication systems. Conventional physics models require detailed environmental knowledge, while stochastic replay methods are constrained by the limited diversity of measured channels and often fail to generalize to unseen scenarios, reducing their practical applicability. To address these challenges, we propose StableUASim, a pre-trained conditional latent diffusion surrogate model that captures the stochastic dynamics of underwater acoustic communication channels. Leveraging generative modeling, StableUASim produces diverse and statistically realistic channel realizations, while supporting conditional generation from specific measurement samples. Pre-training enables rapid adaptation to new environments using minimal additional data, and the autoencoder latent representation facilitates efficient channel analysis and compression. Experimental results demonstrate that StableUASim accurately reproduces key channel characteristics and communication performance, providing a scalable, data-efficient, and physically consistent surrogate model for both system design and machine learning-driven underwater applications. In this work, we focus on sparse underwater channels, and expanding the diversity of the pre-training dataset is expected to further improve generalization to a broader range of underwater propagation environments.
