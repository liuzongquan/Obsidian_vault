---
title: "Flat Features, Detailed Images? Simple Detail Control for Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02551"
tags: ["扩散Transformer", "细节控制", "免训练"]
---

# Flat Features, Detailed Images? Simple Detail Control for Diffusion Transformers

发现细节增强提示会提升token能量分布熵，据此提出免训练、连续可调的细节控制方法。

[阅读原文](https://arxiv.org/abs/2611.02551)

## 内容

arXiv:2611.02551v1 Announce Type: new
Abstract: Prompt engineering is commonly used to encourage text-to-image models to generate more detailed images. However, it does not provide reliable, continuous, or disentangled control. We analyze feature tokens produced with and without detail-enhancing prompts across six diffusion transformers and observe a common pattern: these prompts tend to increase the entropy of each token's energy distribution while largely preserving its ordering. That is, flattening the distribution increases the level of detail. Motivated by this counter-intuitive finding, we introduce a simple training-free approach that continuously adjusts the level of detail according to a scalar. Specifically, it shifts the squared channel magnitudes of each token toward a higher entropy distribution with a time-aware scheduler to concentrate the intervention at intermediate sampling steps. Across extensive experiments on different types of diffusion transformers, we show that our approach provides continuous control over detail metrics while largely preserving image quality and semantic structure. It requires only a few lines of code and adds negligible inference time overhead.
