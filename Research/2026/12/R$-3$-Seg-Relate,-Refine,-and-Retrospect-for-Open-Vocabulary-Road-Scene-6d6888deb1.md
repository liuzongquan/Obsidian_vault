---
title: "R$^3$-Seg: Relate, Refine, and Retrospect for Open-Vocabulary Road-Scene Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05079"
tags: ["开放词汇分割", "道路场景", "自动驾驶"]
---

# R$^3$-Seg: Relate, Refine, and Retrospect for Open-Vocabulary Road-Scene Segmentation

R3-Seg用类别关系图注意力与跨视图回顾提升开放词汇道路场景分割，四数据集平均mIoU最高。

[阅读原文](https://arxiv.org/abs/2612.05079)

## 内容

arXiv:2612.05079v1 Announce Type: new
Abstract: Open-vocabulary road-scene segmentation, gaining much attention in autonomous driving recently, requires generalization to both unseen categories and new visual domains. However, appearance shifts can disrupt the pretrained alignment between pixel features and category semantics. Supervision over a limited set of categories can also bias adaptation toward supervised classes. To address these challenges, we propose R$^3$-Seg, a model that uses category relations to transfer semantic knowledge beyond supervised classes, while preserving pretrained pixel-semantic alignment. It integrates a graph attention network, refinement of pixel-category alignment, and cross-view knowledge retrospection to enhance cross-domain and unseen-category generalization. Across the Cityscapes, ACDC, BDD100K, and Mapillary Vistas datasets, R$^3$-Seg obtains average mIoUs of 59.92% and 62.07% under the inductive and transductive protocols, respectively. Both averages are the highest among the compared methods. Meanwhile, R$^3$-Seg retains over 95% of its clean-input mIoU under an 80% reduction in either brightness or contrast, which demonstrates strong stability and robustness.
