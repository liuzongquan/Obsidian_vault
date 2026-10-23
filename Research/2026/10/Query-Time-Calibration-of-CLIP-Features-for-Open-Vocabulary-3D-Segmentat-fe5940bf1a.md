---
title: "Query-Time Calibration of CLIP Features for Open-Vocabulary 3D Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30908"
tags: ["CLIP", "3D分割", "查询时校准"]
---

# Query-Time Calibration of CLIP Features for Open-Vocabulary 3D Segmentation

提出查询时校准方法，对CLIP提升特征的场景方向做部分扣除并白化文本原型，在7种提升方法和4个数据集上均提升mIoU且无需重训。

[阅读原文](https://arxiv.org/abs/2610.30908)

## 内容

arXiv:2610.30908v1 Announce Type: cross
Abstract: Lifting vision-language features such as CLIP into 3D Gaussian reconstructions enables open-vocabulary segmentation through natural-language queries. Although CLIP represents a broad range of semantic concepts, the lifted features of individual scenes can exhibit strong directional concentration, while raw cosine similarity does not account for the scene-specific feature distribution. We show that substantial segmentation gains can be obtained by changing how a fixed lifted feature field is compared with text. Our method partially subtracts a shared scene direction from visual features and text prototypes and whitens text prototypes using a fixed reference vocabulary of generic terms. It then uses soft clustering for multiclass prediction and CSLS with a relevance margin against the reference vocabulary for single-query prediction. Beyond reducing directional concentration, scene centering improves class-relative feature separation in every evaluated scene. Across seven lifting methods and four datasets, the resulting query-time calibration consistently improves mean intersection over union in both multiclass and single-query segmentation. These gains require no retraining, source-image re-encoding, or feature re-lifting, demonstrating the value of scene-conditioned comparison for making better use of existing lifted representations.
