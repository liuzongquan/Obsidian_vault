---
title: "Beyond Token-Level Cross-Entropy: Fr\\'echet Distributional Post-Training for Autoregressive Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00562"
tags: ["FD-loss", "自回归生成", "Fréchet距离"]
---

# Beyond Token-Level Cross-Entropy: Fr\'echet Distributional Post-Training for Autoregressive Image Generation

提出用表示空间Fréchet距离作为唯一目标对预训练离散自回归图像生成器进行后训练，在ImageNet 256×256上平均降低FID 41.4%。

[阅读原文](https://arxiv.org/abs/2608.00562)

## 内容

arXiv:2608.00562v2 Announce Type: replace
Abstract: Autoregressive image generators are commonly pretrained with token-level cross-entropy under teacher forcing, yet evaluated by the distributional quality of decoded images. This creates an objective mismatch, because categorical errors have unequal image-level consequences, and a context mismatch, because inference conditions on model-generated histories. We adapt the FD loss of Yang et al.\ to post-train a pretrained discrete generator using representation-space Fr\'echet distance as the sole objective. A dual-pass scheme first constructs detached rollout contexts through gradient-free generation under the model's native inference configuration, then performs differentiable replay with a probability-level straight-through estimator (STE) that reuses the sampled tokens in the forward pass while propagating image-level gradients through temperature-scaled probabilities. Only the generator is updated, while the tokenizer and feature extractors remain frozen. Across eight completed configurations from four generator families on class-conditional ImageNet at $256\times256$, FD-loss post-training reduces FID and $\mathrm{FD}\_{r6}$ by 41.4% and 52.0% on average. TiTok-B-64 reaches the lowest post-training FID, improving from 2.42 to 1.43 without adding parameters or inference steps.
