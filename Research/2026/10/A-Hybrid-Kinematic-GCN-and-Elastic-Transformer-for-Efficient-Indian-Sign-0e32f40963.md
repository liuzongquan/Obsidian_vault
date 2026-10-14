---
title: "A Hybrid Kinematic GCN and Elastic Transformer for Efficient Indian Sign Language Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14680"
tags: ["印度手语识别", "GCN", "Elastic Transformer"]
---

# A Hybrid Kinematic GCN and Elastic Transformer for Efficient Indian Sign Language Recognition

论文提出运动学条件自适应GCN与弹性Transformer混合框架做印度手语识别，并构建120类9453视频数据集，准确率89.8%。

[阅读原文](https://arxiv.org/abs/2610.14680)

## 内容

arXiv:2610.14680v1 Announce Type: new
Abstract: Sign Language Recognition (SLR) presents complex challenges due to variable signing speeds and spatial intricacies. Specifically, Indian Sign Language (ISL) requires precise modeling of its inherently bimanual nature and is bottlenecked by the scarcity of large-vocabulary benchmarks and the inability of standard models to handle irregular signing velocities. To address this, a structurally-aware hybrid framework for efficient, gloss ISL recognition is proposed. To minimize computational redundancy, an entropy-driven SVD sampler that dynamically extracts informative keyframes is used. Because this subsampling creates irregular physical time gaps, the proposed architecture employs a Continuous Dual Positional Encoding paired with a distance-aware Elastic Transformer to preserve natural signing rhythm. Spatially, a Kinematically-Conditioned Adaptive GCN explicitly models bimanual geometry using unified bone-joint features. To validate our framework, a 120-class, 9,453-video native ISL dataset is created. Augmented by Physical Node Dropout and ArcFace optimization to mitigate subject-specific memorization, our framework achieves a competitive 89.8% accuracy, establishing a strong baseline for complex sign language modeling.
