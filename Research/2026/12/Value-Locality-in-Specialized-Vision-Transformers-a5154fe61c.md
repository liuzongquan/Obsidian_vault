---
title: "Value Locality in Specialized Vision Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03809"
tags: ["ViT", "值局部性", "免训练压缩"]
---

# Value Locality in Specialized Vision Transformers

分析ViT注意力值局部性，提出无需重训练的结构变换构建专用ViT。

[阅读原文](https://arxiv.org/abs/2612.03809)

## 内容

arXiv:2612.03809v1 Announce Type: cross
Abstract: Transformers have achieved remarkable success in computer vision, yet the Vision Transformer (ViT) architecture remains computationally and memory intensive due to the quadratic cost of self-attention and large intermediate activations. Many deployments apply ViTs to specialized tasks, where full model generality is unnecessary. We analyze how general-purpose ViTs behave under such conditions and identify a key property: strong value locality in the attention block. This redundancy enables the construction of Specialized Vision Transformers (S=ViTs) through structural transformations -- without retraining -- paving the way for lightweight, training-free compression techniques that preserve accuracy while significantly improving efficiency.
