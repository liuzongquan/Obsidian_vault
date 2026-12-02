---
title: "Structured State-Space Regularization for Generation-Friendly Image Tokenization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.11089"
tags: ["图像分词器", "状态空间正则", "谱结构"]
---

# Structured State-Space Regularization for Generation-Friendly Image Tokenization

从状态空间模型视角推导正则项，迫使潜空间编码图像频谱结构，在几乎不损重建的情况下提升生成性能。

[阅读原文](https://arxiv.org/abs/2604.11089)

## 内容

arXiv:2604.11089v3 Announce Type: replace
Abstract: Image tokenizers play a central role in modern generative models, where the structure of the latent space critically determines the downstream generation performance. A key but underexplored property of effective latent representations is spectral organization, the ability to encode information across frequency components. In this work, we introduce structured state-space regularization, a principled approach to inducing spectral structure in latent spaces. We derive a regularization objective by revisiting state-space models (SSMs) as systems mimicking a basis function's behavior. This perspective reveals that hidden states of SSMs are induced to capture the frequency components, resulting in a novel regularizer that enforces the latent space to capture spectral structure of images. Experiments demonstrate that our regularizer improves the generative performance of image tokenizers while incurring only minimal loss in their reconstruction fidelity.
