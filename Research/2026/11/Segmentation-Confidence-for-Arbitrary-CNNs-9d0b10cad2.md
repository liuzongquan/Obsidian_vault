---
title: "Segmentation Confidence for Arbitrary CNNs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37431"
tags: ["分割置信度", "不确定性", "医学分割"]
---

# Segmentation Confidence for Arbitrary CNNs

提出可加装于任意CNN分割流程的体素不确定性方法与单样本置信度评分。

[阅读原文](https://arxiv.org/abs/2610.37431)

## 内容

arXiv:2610.37431v2 Announce Type: replace
Abstract: Convolutional neural networks (CNN) are widely used for medical image segmentation. However, they lack an inherent measure of confidence. Existing methods for estimating prediction uncertainty often require a custom network architecture and/or dedicated training setups and need to be trained from scratch. In addition, the deduction of a single confidence score per input from the uncertainty maps is not always straightforward. In this study, we explore voxel-based uncertainty estimation methods that can be added to existing segmentation pipelines without training from scratch. We also propose a novel method to estimate a single confidence score from the uncertainty maps. Our evaluations on different ROIs and modalities suggest that our confidence score can predict segmentation performance in unseen data.
