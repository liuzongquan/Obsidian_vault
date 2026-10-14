---
title: "ML-CLAPPS: A Probabilistic Framework for Imbalanced Multilabel Learning under Class Prioritization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15816"
tags: ["ML-CLAPPS", "多标签学习", "类别不平衡"]
---

# ML-CLAPPS: A Probabilistic Framework for Imbalanced Multilabel Learning under Class Prioritization

提出可学习采样器ML-CLAPPS，解决多标签不平衡并支持类别优先级。

[阅读原文](https://arxiv.org/abs/2610.15816)

## 内容

arXiv:2610.15816v1 Announce Type: cross
Abstract: Real-world datasets often exhibit severe class imbalance, degrading the performance of deep learning models, particularly on rare classes. While imbalance is well studied in binary and multiclass settings, it is substantially more challenging in multilabel problems due to complex label co-occurrence. In clinical applications such as ECG classification, this challenge is coupled with a second critical challenge: the need to prioritize high-risk conditions, regardless of their prevalence, to mitigate the high cost of false negatives. We introduce the Multilabel Class-Prioritized Probabilistic Sampler (ML-CLAPPS), a learnable sampler that optimizes a distribution over training instances to control the model's exposure to different classes. This approach addresses multilabel imbalance while enabling prioritization of significant conditions via a user-defined importance vector (IV). Empirical evaluation on a real-world multilabel ECG image dataset demonstrates that ML-CLAPPS achieves state-of-the-art performance. We show that it aligns class exposure with the specified IV, and that increasing a class's importance leads to corresponding improvements in its classification performance, enabling explicit prioritization of clinically critical conditions.
