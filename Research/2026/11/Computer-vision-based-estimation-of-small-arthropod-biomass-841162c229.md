---
title: "Computer vision-based estimation of small arthropod biomass"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.06362"
tags: ["生物量估计", "计算机视觉", "节肢动物"]
---

# Computer vision-based estimation of small arthropod biomass

用图像预测小型节肢动物干重，结合面积与下沉速度特征及深度学习，中位误差10%-20%。

[阅读原文](https://arxiv.org/abs/2603.06362)

## 内容

arXiv:2603.06362v2 Announce Type: replace
Abstract: The ability to estimate invertebrate biomass using only images could help scaling up quantitative biodiversity monitoring efforts. Computer vision-based methods have the potential to omit the manual, time-consuming, and destructive process of dry weighing specimens. We present two approaches for dry mass estimation that do not require additional manual effort apart from imaging the specimens: fitting a linear model with novel predictors, automatically calculated by an imaging device, and training a family of end-to-end deep neural networks for the task, using single-view, multi-view, and metadata-aware architectures. We propose using area and sinking speed as predictors. These can be calculated with BIODISCOVER, which is a dual-camera system that captures image sequences of specimens sinking in an ethanol column. For this study, we collected a large dataset of dry mass measurement and image sequence pairs to train and evaluate models. We show that our methods can estimate specimen dry mass even with complex and visually diverse specimen morphologies. Combined with automatic taxonomic classification, our approach achieves a median individual error of 10%-20% and produces group-level dry mass distributions that do not differ significantly from observed distributions. We highlight the importance of choosing appropriate evaluation metrics, and encourage using both percentage errors and absolute errors as metrics, because they measure different properties. We also explore different optimization losses, data augmentation methods, and model architectures for training deep-learning models.
