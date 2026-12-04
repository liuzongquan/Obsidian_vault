---
title: "BIGFix: Bidirectional Image Generation with Token Fixing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.12231"
tags: ["BIGFix", "token修正", "并行token预测"]
---

# BIGFix: Bidirectional Image Generation with Token Fixing

提出BIGFix在同一次前向中修正先前采样的token而无需辅助网络，训练时用同图换token破坏上下文，在ImageNet-256、GPIC、UCF-101等任务上显著提升质量。

[阅读原文](https://arxiv.org/abs/2510.12231)

## 内容

arXiv:2510.12231v2 Announce Type: replace
Abstract: Recent advances in image and video generation have raised significant interest from both academia and industry. A key challenge in this field is to improve both inference efficiency and quality, as model size and the number of inference steps directly impact the commercial viability of generative models while also posing fundamental scientific challenges. A promising direction involves combining auto-regressive sequential token modeling with multi-token prediction per step, reducing inference time by up to an order of magnitude. However, predicting multiple tokens in parallel can introduce structural inconsistencies due to token incompatibilities, as capturing complex joint dependencies during training remains challenging. Standard multi-token samplers keep every token once it is sampled, and existing correction methods rely on an auxiliary critic network or a separate correction stage. We propose BIGFix, which revises previously sampled tokens in the same forward pass that predicts the next ones, without any auxiliary network. During training, a fraction of the context tokens is replaced by tokens swapped from the same image, a corruption that preserves the token distribution of the image, and the model learns to both restore the context and predict the next tokens. Our method preserves the efficiency benefits of parallel token prediction while significantly enhancing generation quality. We evaluate our approach on class-to-image (ImageNet-256, CIFAR-10), text-to-image (GPIC), class-to-video (UCF-101) and image-to-video (NuScenes), demonstrating substantial improvements across multiple tasks. Code and pre-trained models are available at https://github.com/valeoai/BigFix
