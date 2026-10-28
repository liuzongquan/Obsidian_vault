---
title: "Dense Representation Learning and Differentiable Shape Modeling for Spine Landmark Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36951"
tags: ["脊柱标志点", "像素对比学习", "形状先验"]
---

# Dense Representation Learning and Differentiable Shape Modeling for Spine Landmark Detection

将脊柱标志点检测转为像素级对比表示学习，并结合可学习形状先验，在AASCE与两个私有X射线数据集上具竞争力。

[阅读原文](https://arxiv.org/abs/2610.36951)

## 内容

arXiv:2610.36951v1 Announce Type: cross
Abstract: Spine landmark detection from spinal X-ray is a key step for estimating spine deformation severity, for building biomechanical models, and for pre-operative planning. We reframe anatomical landmark detection as a pixel-level contrastive representation learning problem, matching dense pixel embeddings with landmark prototypes. Surprisingly, even with a generic U-Net backbone, this formulation results in more discriminative heatmaps compared to the traditional heatmap regression paradigm, leading to improved discrimination between vertebral corners on distinct vertebra. Furthermore, we combine the resulting heatmaps with learnable shape priors over the global configuration of spinal landmarks to resolve ambiguities in landmark locations, yielding a simple and practical approach to spinal landmark detection. Our approach is competitive, in terms of landmark accuracy and clinical parameter estimation, with the state-of-the-art on the public AASCE dataset and on two private spinal X-ray datasets. Our code and pre-trained weights are available at https://github.com/BioMedTP/Pix2Point.
