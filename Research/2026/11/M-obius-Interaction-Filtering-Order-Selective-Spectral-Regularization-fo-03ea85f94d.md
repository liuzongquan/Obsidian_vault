---
title: "M\\\"obius Interaction Filtering: Order-Selective Spectral Regularization for Multimodal Humor Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12913"
tags: ["MoIF", "多模态幽默检测", "谱正则"]
---

# M\"obius Interaction Filtering: Order-Selective Spectral Regularization for Multimodal Humor Detection

提出Möbius交互过滤MoIF对多模态交互阶数做谱正则，UR-FUNNY上达70.6%准确率与加权F1。

[阅读原文](https://arxiv.org/abs/2611.12913)

## 内容

arXiv:2611.12913v1 Announce Type: cross
Abstract: Multimodal humor detection requires interpreting language, vocal delivery, and visual behavior jointly. Expressive fusion must also regulate how interactions of different orders enter the final judgment. We propose M\"obius Interaction Filtering (MoIF), which learns a modality-subset prediction function and imposes order-selective spectral regularization through its aggregation structure. Private temporal encoders and balanced reciprocal interaction construct supervised unimodal, bimodal, and trimodal predictors. Their uniform aggregate is exactly a M\"obius-domain filter with a geometrically decreasing interaction-order response. This formulation retains higher-order representations while regulating their contribution to prediction. Controlled UR-FUNNY perturbations reveal a pronounced decline in label-aligned signal-to-noise ratio across interaction orders. The induced filter improves the final ratio by 1.62-2.79 times relative to the co-trained trimodal predictor while preserving its own clean class-aligned signal under perturbation. Five-seed experiments achieve 70.6% accuracy and weighted F1 on UR-FUNNY, exceeding thirteen reproduced methods on these detection metrics. CMU-MOSI and CMU-MOSEI evaluations establish applicability to sentiment prediction, and cross-seed analyses show more stable estimates on all three datasets. MoIF connects the organization of multimodal interactions to their statistical reliability through an executable spectral constraint. Code is available at https://github.com/D-ST-Sword/MoIF.
