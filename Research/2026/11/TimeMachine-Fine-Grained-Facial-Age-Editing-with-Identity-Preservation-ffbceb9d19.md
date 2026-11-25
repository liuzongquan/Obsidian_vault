---
title: "TimeMachine: Fine-Grained Facial Age Editing with Identity Preservation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.11284"
tags: ["TimeMachine", "人脸年龄编辑", "身份保持"]
---

# TimeMachine: Fine-Grained Facial Age Editing with Identity Preservation

提出TimeMachine扩散框架与HFFA百万级数据集，实现细粒度年龄编辑并保持身份一致性。

[阅读原文](https://arxiv.org/abs/2508.11284)

## 内容

arXiv:2508.11284v3 Announce Type: replace
Abstract: With the advancement of generative models, facial image editing has made significant progress. However, achieving fine-grained age editing while preserving personal identity remains a challenging task. In this paper, we propose TimeMachine, a unified diffusion-based framework for accurate facial age editing with identity preservation. TimeMachine employs fine-grained age conditions and a Multi-Cross-Attention module to decouple the dedicated age and identity conditions. This branch-wise design enables controllable age transformation while maintaining identity consistency. Furthermore, we introduce an Age Classifier Guidance (ACG) module that predicts age embeddings from latent denoising features without reconstructing images during training. This lightweight training-only predictor provides additional age-related supervision and is removed during inference. To support large-scale training, we construct HFFA (High-quality Fine-grained Facial-Age), a million-scale collection of high-resolution face images annotated with captions, identity embeddings, MiVOLO-estimated numerical ages, and age embeddings. Extensive experiments across five public face datasets demonstrate that TimeMachine achieves superior age accuracy and identity preservation relative to the evaluated baselines, with consistent conclusions across five age estimators.
