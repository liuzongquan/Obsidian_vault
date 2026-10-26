---
title: "Augmentation Strategy for DINO in Glaucoma Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32511"
tags: ["DINO", "青光眼分类", "数据增强"]
---

# Augmentation Strategy for DINO in Glaucoma Classification

分析DINO默认增强在眼底图像上失效，重设计裁剪策略使表示偏向诊断关键特征，提升青光眼分类泛化。

[阅读原文](https://arxiv.org/abs/2610.32511)

## 内容

arXiv:2610.32511v1 Announce Type: new
Abstract: Self-supervised learning (SSL) offers a promising approach to medical image representation learning, yet augmentation strategies of SSL frameworks validated on natural images do not reliably transfer to specialized medical imaging domains. We analyze DINO, a knowledge-distillation based SSL framework, and empirically demonstrate that its default augmentation strategy produces unreliable representations for retinal fundus images, degrading downstream glaucoma classification performance. Guided by the principle that effective cropped views should share minimal redundant information while retaining clinically relevant signal, we redesign DINO's augmentation strategy. Our approach biases the learned representations toward diagnostically critical features rather than low-level image statistics. We evaluate our method for glaucoma classification by training a linear classifier on the frozen representations, achieving strong generalization across seven benchmark datasets. URL for code and weights: https://github.com/ashish-256/task\_dino
