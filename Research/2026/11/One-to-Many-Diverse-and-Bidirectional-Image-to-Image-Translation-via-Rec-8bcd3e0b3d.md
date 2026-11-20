---
title: "One-to-Many: Diverse and Bidirectional Image-to-Image Translation via Rectified Flow"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26058"
tags: ["O2MFlow", "图像翻译", "整流流"]
---

# One-to-Many: Diverse and Bidirectional Image-to-Image Translation via Rectified Flow

提出O2MFlow潜条件整流流模型，在单一传输框架内实现一对多生成与反向翻译。

[阅读原文](https://arxiv.org/abs/2611.26058)

## 内容

arXiv:2611.26058v1 Announce Type: new
Abstract: Many paired image-to-image translation tasks admit multiple valid target appearances, while training provides only one target per source. We propose One-to-Many Flow (O2MFlow), a latent-conditioned Rectified Flow (RF) model for one-to-many generation and backward translation (target$\rightarrow$source) within a single transport framework. Conditioning the RF dynamics on an appearance latent turns transport into a family of latent-indexed bijections: a fixed latent gives a mapping that is inverted by time-reversed integration, and sampled latents produce diverse outputs for the same input. We formalize reusable appearance variations as Shared Latent Transport and show that Kullback--Leibler (KL) regularization directly controls the source--latent distribution gap between training and generation. Across three benchmarks, O2MFlow offers dataset-dependent forward diversity--fidelity trade-offs and the lowest backward LPIPS-Dist among evaluated methods, with the lowest backward FID on two benchmarks.
