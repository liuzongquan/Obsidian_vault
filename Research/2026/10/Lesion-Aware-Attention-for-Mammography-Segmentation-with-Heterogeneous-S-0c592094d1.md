---
title: "Lesion-Aware Attention for Mammography Segmentation with Heterogeneous Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15612"
tags: ["乳腺X线", "病灶分割", "异质监督"]
---

# Lesion-Aware Attention for Mammography Segmentation with Heterogeneous Supervision

提出双分支框架与病灶注意力分类器，在混合监督下提升乳腺X线开放词汇病灶分割。

[阅读原文](https://arxiv.org/abs/2610.15612)

## 内容

arXiv:2610.15612v1 Announce Type: new
Abstract: Accurate lesion segmentation in mammography is important for computer-aided breast cancer diagnosis, but dense pixel-level annotations remain costly and limited. Existing public segmentation datasets usually cover only a small set of lesion types with manually delineated masks, whereas larger mammography datasets often provide only image-level diagnostic labels. This annotation mismatch makes it difficult to train segmentation models that can generalize to rare or weakly annotated lesion categories. To address this problem, we study open-vocabulary mammographic lesion segmentation under a mixed-supervision setting, where pixel-level masks are available for base lesion categories and image-level labels are available for a broader set of categories. We propose a two-branch framework that jointly learns from segmentation data and classification data. The segmentation branch learns lesion boundaries from annotated masks, while the classification branch introduces additional image-level semantic supervision. To better transfer image-level supervision to lesion-relevant regions, we further introduce a Lesion-wise Attentive Classifier that maintains category-specific feature prototypes and generates lesion-aware attention maps for foreground feature pooling. This design reduces the influence of background tissue and encourages more compact lesion representations. Experiments on multiple mammography datasets show that the proposed method consistently improves open-vocabulary segmentation baselines on both base and novel lesion categories, while reducing the gap to fully supervised models that require dense target-domain masks. Qualitative results further indicate that our method produces more complete lesion localization for small, low-contrast, and visually subtle mammographic findings.
