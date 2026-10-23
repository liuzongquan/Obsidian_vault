---
title: "A Study of the Limits of Collaborative DCT-Based Image Denoising via Interpretable Neural Networks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.29334"
tags: ["DeepBM3D", "DCT去噪", "可解释网络"]
---

# A Study of the Limits of Collaborative DCT-Based Image Denoising via Interpretable Neural Networks

提出可全微分的DeepBM3D，将非局部块分组与DCT域维纳滤波训练化，去噪性能优于经典与混合基线。

[阅读原文](https://arxiv.org/abs/2609.29334)

## 内容

arXiv:2609.29334v2 Announce Type: replace
Abstract: Image denoising remains a fundamental problem in image restoration, with applications in photography, biomedical, and scientific imaging. Modern deep neural networks achieve strong performance by learning powerful image priors, but often rely on large black-box models with limited interpretability. In contrast, DCT-based sliding-window and collaborative filtering methods such as BM3D offer clear algorithmic structure, but depend on handcrafted and non-differentiable operations. This work studies how far such structured collaborative filtering principles can be pushed when reformulated as trainable models. We introduce DeepBM3D, a compact fully differentiable architecture that combines non-local patch grouping, DCT-domain filtering, and multi-stage refinement within a BM3D-inspired pipeline. Lightweight convolutional feature extractors guide patch grouping, while filtering is performed through learned Wiener weights in the DCT domain. Experiments show that DeepBM3D improves over classical and hybrid baselines, remains competitive with FFDNet at low and moderate noise levels, and performs particularly well on repetitive textures.
