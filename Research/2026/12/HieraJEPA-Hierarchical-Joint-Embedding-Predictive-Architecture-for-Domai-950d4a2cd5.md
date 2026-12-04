---
title: "HieraJEPA: Hierarchical Joint-Embedding Predictive Architecture for Domain-Adaptive Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05262"
tags: ["HieraJEPA", "域自适应检测", "JEPA"]
---

# HieraJEPA: Hierarchical Joint-Embedding Predictive Architecture for Domain-Adaptive Object Detection

提出HieraJEPA层级掩码潜在预测用于域自适应目标检测，多个基准mAP提升。

[阅读原文](https://arxiv.org/abs/2612.05262)

## 内容

arXiv:2612.05262v1 Announce Type: new
Abstract: Domain-adaptive object detection (DAOD) transfers knowledge from labeled source images to an unlabeled target domain. Pseudo-labels and masked task consistency constrain a detector's outputs without explicitly requiring it to predict latent features throughout its feature hierarchy. To complement these constraints, we introduce HieraJEPA, a hierarchical masked latent prediction approach for DAOD. Separate predictors estimate unmasked exponential moving average (EMA) teacher representations from masked target views at four backbone stages with different spatial resolutions. We then complement fixed-labeler supervision with a teacher-guided sparse detection consistency term, jointly supervising context representations at object and feature levels. Across three benchmarks covering six adaptation settings, HieraJEPA achieves a mean average precision (mAP) of 59.8% on Cityscapes to Foggy Cityscapes and 52.4% on BDD100K Day to Night, and matches or exceeds the strongest compared result in five settings, including three of the four ACDC conditions. Ablations with and without sparse consistency show gains from JEPA. Under matched detection supervision, hierarchical prediction achieves 0.5 to 1.2 points higher mAP than final-stage prediction across all settings.
