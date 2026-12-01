---
title: "ORDR-DETR: Objectness-Guided Query Ranking and Detail Refinement for Fine-Grained Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40976"
tags: ["ORDR-DETR", "细粒度检测", "DETR"]
---

# ORDR-DETR: Objectness-Guided Query Ranking and Detail Refinement for Fine-Grained Object Detection

提出ORDR-DETR，解耦查询排序与细粒度分类，并注入旋转对齐RoI特征提升检测。

[阅读原文](https://arxiv.org/abs/2611.40976)

## 内容

arXiv:2611.40976v1 Announce Type: new
Abstract: DETR-based fine-grained object detection (FGOD) remains challenging because the shared classification score is used for both query ranking and fine-grained recognition, and decoder queries lack local details from low-level RoI features. To address these issues, we propose ORDR-DETR (Objectness-guided query Ranking and Detail Refinement DETR), which decouples query ranking from fine-grained recognition and enhances decoder queries with local detail refinement. First, we propose OGQR, which splits the head into a ranking branch and a fine-grained classification branch. The ranking branch is trained with one-to-one supervision for quality-aware ranking, while the classification branch uses one-to-many supervision for fine-grained semantics. We further propose DQR, which injects rotation-aligned RoI features into late decoder queries to improve fine-grained discrimination. On MAR20, ShipRSImageNet, and FAIR1M-v2.0, ORDR-DETR achieves state-of-the-art AP$\_{50}$ of 85.80, 76.30, and 50.97, respectively, surpassing strong two-stage FGOD methods with an end-to-end DETR pipeline. Code is available at https://github.com/AIRVIC-Lab/ORDR-DETR.
