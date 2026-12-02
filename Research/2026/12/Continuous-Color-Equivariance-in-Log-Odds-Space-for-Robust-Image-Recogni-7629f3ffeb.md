---
title: "Continuous Color Equivariance in Log-Odds Space for Robust Image Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01023"
tags: ["Con-CEN", "颜色等变", "HSV"]
---

# Continuous Color Equivariance in Log-Odds Space for Robust Image Recognition

提出Con-CEN连续颜色等变网络，在log-odds空间建模HSV变换，可施加于Transformer与CNN并在五个基准降低色偏下的分类错误。

[阅读原文](https://arxiv.org/abs/2612.01023)

## 内容

arXiv:2612.01023v1 Announce Type: new
Abstract: Color carries discriminative information for visual recognition, yet changes in illumination, camera response, and image processing alter the observed color and can degrade classification accuracy. Color-equivariant networks address this problem by making features transform predictably with color while retaining color information. Existing designs, however, are exactly equivariant only to a discrete set of sampled transformations, whereas real color changes are continuous. We introduce continuous color-equivariant networks (Con-CEN), which are provably equivariant to continuous hue, saturation, and value (HSV) transformations without a sampled color-group dimension and apply to both Transformers and CNNs. We model hue changes as rotations and saturation and value changes as log-odds translations that remain within their bounded intervals, and represent both with rotation and shear matrices. An invariant context stream computes attention weights or convolutional gates, while an equivariant stream propagates absolute color information through the network to the classifier, which can then exploit color when it is informative. Experiments show that the features follow the predicted transformations exactly, and Con-CEN reduces classification error under random HSV shifts on five natural-image benchmarks and under five common photographic adjustments.
