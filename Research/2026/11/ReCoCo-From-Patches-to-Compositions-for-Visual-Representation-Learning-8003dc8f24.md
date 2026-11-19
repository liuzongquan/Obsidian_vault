---
title: "ReCoCo: From Patches to Compositions for Visual Representation Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24806"
tags: ["ReCoCo", "区域组合一致性", "自监督学习"]
---

# ReCoCo: From Patches to Compositions for Visual Representation Learning

提出ReCoCo通过区域组合一致性扩展跨视图自监督，无需patch对应或语义分组，提升分割、聚类和区域检索。

[阅读原文](https://arxiv.org/abs/2611.24806)

## 内容

arXiv:2611.24806v1 Announce Type: new
Abstract: Self-supervised learning has produced powerful visual representations, yet learning strong dense features remains challenging. While consistency between augmented views provides strong image-level supervision, extending this principle to local visual content is less straightforward. Existing approaches often match individual patches across views or identify coherent regions, introducing uncertainties in correspondence estimation and assumptions about how visual content should be grouped. We introduce ReCoCo (Regional Composition Consistency), a principled approach that extends cross-view consistency to the regional level without requiring such correspondences or semantic grouping. ReCoCo represents the content shared between augmented views through compositions of their patch-level predictions over learned visual prototypes. By aligning these compositions, the model learns from regions containing multiple visual concepts without requiring them to be separated beforehand. ReCoCo integrates naturally with teacher-student self-distillation and introduces no additional learned parameters. Extensive experiments demonstrate substantial improvements in frozen-feature segmentation, clustering, and regional retrieval while maintaining competitive image-level recognition, alleviating the trade-off between dense and global representation quality.
