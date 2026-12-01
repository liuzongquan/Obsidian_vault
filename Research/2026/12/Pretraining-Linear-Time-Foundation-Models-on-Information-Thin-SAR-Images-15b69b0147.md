---
title: "Pretraining Linear-Time Foundation Models on Information-Thin SAR Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40319"
tags: ["SARVim", "SAR基础模型", "线性时间Mamba"]
---

# Pretraining Linear-Time Foundation Models on Information-Thin SAR Images

提出SARVim，在百万SAR图像上预训练双向Mamba-3编码器，八项基准中七项领先且长图成本近恒定。

[阅读原文](https://arxiv.org/abs/2611.40319)

## 内容

arXiv:2611.40319v1 Announce Type: new
Abstract: Most synthetic aperture radar (SAR) foundation models follow the optical recipe: Transformers, often initialized from ImageNet, pretrained with masked image modeling, plus designs that suppress speckle as interference. This recipe pays the quadratic cost of softmax attention on large scenes and does not ask where the task information lies. We argue that SAR scenes with homogeneous clutter and sparse targets are information-thin: clutter reduces to a few local statistics that a recurrence can update, speckle creates no information shared across regions, and task evidence concentrates on sparse scattering structures. A fixed-size recurrent state can thus summarize the clutter and hold the few structures, so a linear-time encoder can suffice if pretraining teaches it what to keep. We therefore pretrain SARVim, a bidirectional Mamba-3 encoder, from scratch on MillionSAR, 1.07M images from 29 public SAR datasets. Physics-aware masked pretraining masks tokens by scatter saliency and reconstructs structure and clutter statistics instead of speckled pixels, while a scatter-aware spatial gate in every block emphasizes scattering structures. SARVim-B outperforms comparable-size foundation models on seven of eight detection, classification, and segmentation benchmarks, and its per-token cost stays nearly constant from 640 to 2048 pixels, against up to 6.8x growth for global-attention Transformers. Code, models, and MillionSAR will be released.
