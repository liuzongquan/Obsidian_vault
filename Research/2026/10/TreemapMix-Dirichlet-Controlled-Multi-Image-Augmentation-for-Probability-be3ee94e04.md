---
title: "TreemapMix: Dirichlet-Controlled Multi-Image Augmentation for Probability and Ordinal Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38265"
tags: ["TreemapMix", "多图混合", "Dirichlet"]
---

# TreemapMix: Dirichlet-Controlled Multi-Image Augmentation for Probability and Ordinal Supervision

提出用Dirichlet采样的树图布局对多图增强，分别支持软标签与序数监督，ImageNet-1K上校准误差与Top-1各有优势。

[阅读原文](https://arxiv.org/abs/2610.38265)

## 内容

arXiv:2610.38265v1 Announce Type: new
Abstract: Data augmentation improves visual recognition by exposing models to synthetic training examples that encourage generalization beyond the observed data. Mixed-sample methods extend this idea by combining multiple images. However, many common approaches either mix only pairs of images or rely on fixed small layouts, limiting control over source count, visible area proportions, and induced supervision. We propose TreemapMix, a distribution-controlled multi-image augmentation that samples source weights from a Dirichlet distribution and assigns them to area-proportional regions using a treemap partition. The resulting known region areas support two complementary objectives. TreemapMix with soft cross-entropy (SCE) treats areas as soft class-probability targets, while TreemapMix with a Plackett-Luce (PL) objective converts areas into ordinal supervision. On ImageNet-1K under matched training recipes, TreemapMix-SCE achieves substantially lower calibration error than evaluated mixed-sample baselines, while TreemapMix-PL achieves the strongest Top-1 accuracy. Transfer experiments on object detection and instance segmentation suggest that TreemapMix-pretrained features remain useful beyond classification. These results show that controlled multi-image composition can expose the same region-area information as either probability-matching or rank-matching supervision. Code is available at https://github.com/Ejafa/treemapmix.
