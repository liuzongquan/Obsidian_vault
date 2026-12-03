---
title: "Self-Distillation of Hidden Layers for Masked Self-Supervised Representation Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.15553"
tags: ["Bootleg", "自蒸馏", "自监督学习"]
---

# Self-Distillation of Hidden Layers for Masked Self-Supervised Representation Learning

提出Bootleg方法，让模型预测教师多个隐藏层潜在表示，在ImageNet-1K等冻结探测和语义分割上显著优于I-JEPA单视图基线。

[阅读原文](https://arxiv.org/abs/2603.15553)

## 内容

arXiv:2603.15553v3 Announce Type: replace
Abstract: The landscape of self-supervised learning (SSL) is currently dominated by generative approaches (e.g. MAE) that reconstruct raw low-level data, and predictive approaches (e.g. I-JEPA) that predict high-level abstract embeddings. While generative methods are stable due to their reliable training targets based on ground-truth data, they are computationally inefficient for high-redundancy modalities like imagery, and their training objective does not prioritize learning high-level, conceptual features. Conversely, predictive methods often suffer from training instability due to their reliance on the non-stationary targets of final-layer self-distillation. We introduce Bootleg, a method that bridges this divide by tasking the model with predicting latent representations from multiple hidden layers of a teacher. This hierarchical objective forces the model to capture features at varying levels of abstraction simultaneously. We demonstrate Bootleg significantly outperforms comparable single-view baselines (+10% vs. I-JEPA) on frozen probe classification of ImageNet-1K, iNaturalist-21, and VTAB, and semantic segmentation of ADE20K, Cityscapes, and COCO-Stuff. Code is available at https://github.com/scottclowe/bootleg.
