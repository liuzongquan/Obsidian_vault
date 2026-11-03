---
title: "Align Once to Explain: Feature Alignment for Scalable B-cosification of Foundational Vision Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03438"
tags: ["ALOE", "可解释性", "视觉Transformer"]
---

# Align Once to Explain: Feature Alignment for Scalable B-cosification of Foundational Vision Transformers

ALOE一次性无标签特征对齐把视觉基础模型转为B-cos可解释变体，ImageNet top-1提升10.5点。

[阅读原文](https://arxiv.org/abs/2611.03438)

## 内容

arXiv:2611.03438v1 Announce Type: new
Abstract: Foundational vision models have become the de facto standard for many vision tasks due to their strong performance. However, they are notoriously opaque and remain hard to interpret. We present ALOE (ALign Once to Explain), a one-time, label-free feature alignment approach that efficiently converts foundational vision models into inherently interpretable B-cos variants. Once aligned, the B-cos backbone is used as a drop-in replacement across several downstream tasks-amortizing the cost of interpretability. ALOE is robust across pre-training paradigms (supervised, self-supervised, vision-language) and can preserve teacher-level generalization with orders of magnitude less data than training from scratch. On classification, it strongly outperforms vanilla B-cosification (e.g., +10.5 p.p. top-1 on ImageNet for DINOv3 ViT-B/16), retains strong linear probing, k-NN, and zero-shot transfer competitive with foundational backbones (DINOv3, SigLIP2) across diverse downstream datasets. It also preserves spatially structured features useful for dense prediction, while yielding well-localized and highly human-interpretable explanations by design.
