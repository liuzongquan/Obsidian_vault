---
title: "Bigger Text Encoders Can Hurt CLIP Zero-Shot Performance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.05730"
tags: ["CLIP", "文本编码器", "零样本"]
---

# Bigger Text Encoders Can Hurt CLIP Zero-Shot Performance

训练多组CLIP发现文本编码器过大会损害零样本性能，用模态特定权重衰减可恢复，参数减少最多55%。

[阅读原文](https://arxiv.org/abs/2609.05730)

## 内容

arXiv:2609.05730v2 Announce Type: replace-cross
Abstract: Contrastive Language-Image Pretraining (CLIP) is a building block of many machine learning applications. Scaling laws have guided resource allocation for large-scale training, yet prior work treats total CLIP model size as a single variable, without exploring how the capacity split between encoders impacts downstream performance. Here, we train multiple CLIP models with different vision and text encoder sizes on CC3M and CC12M, revealing that for most vision encoders, there is an optimal text encoder size beyond which zero-shot performance degrades---even as total parameter count increases. Exploiting this behavior yields configurations that match the zero-shot performance of the standard ViT-B/16 architecture with up to 55% fewer parameters and 48% fewer FLOPs. We further show that this degradation stems from overfitting induced by the oversized text encoder (i.e., better training fit but worse zero-shot transfer), and that using modality-specific weight decay coefficients not only recovers but improves performance across all degraded configurations. A geometric analysis reveals a trade-off in which scaling the text encoder improves embedding uniformity but worsens cross-modal alignment; we further show that these metrics are predictive of zero-shot performance across our tested architectures. We hope these findings motivate CLIP architectures and training methods that counteract this degradation, a prerequisite for scaling CLIP more reliably across vision and text encoder capacity splits.
