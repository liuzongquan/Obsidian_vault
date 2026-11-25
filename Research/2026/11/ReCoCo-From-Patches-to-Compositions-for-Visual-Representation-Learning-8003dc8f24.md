---
title: "ReCoCo: From Patches to Compositions for Visual Representation Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24806"
tags: ["ReCoCo", "自监督学习", "稠密特征"]
---

# ReCoCo: From Patches to Compositions for Visual Representation Learning

提出区域组成一致性ReCoCo，对齐原型上patch预测的组成，提升冻结特征的分割、聚类与区域检索。

[阅读原文](https://arxiv.org/abs/2611.24806)

## 内容

arXiv:2611.24806v2 Announce Type: replace
Abstract: Self-supervised learning has produced powerful visual representations, yet learning strong dense features remains challenging. While consistency between augmented views provides strong image-level supervision, extending this principle to local visual content is less straightforward. Existing approaches often match individual patches across views or identify coherent regions, introducing uncertainties in correspondence estimation and assumptions about how visual content should be grouped. We introduce ReCoCo (Regional Composition Consistency), a principled approach that extends cross-view consistency to the regional level without requiring such correspondences or semantic grouping. ReCoCo represents the content shared between augmented views through compositions of their patch-level predictions over learned visual prototypes. By aligning these compositions, the model learns from regions containing multiple visual concepts without requiring them to be separated beforehand. ReCoCo integrates naturally with teacher-student self-distillation and introduces no additional learned parameters. Extensive experiments demonstrate substantial improvements in frozen-feature segmentation, clustering, and regional retrieval while maintaining competitive image-level recognition, alleviating the trade-off between dense and global representation quality.
