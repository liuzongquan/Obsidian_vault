---
title: "AutoMIL: Automated Multiple Instance Learning for Whole-Slide Image Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32452"
tags: ["AutoMIL", "全切片分类", "AutoML"]
---

# AutoMIL: Automated Multiple Instance Learning for Whole-Slide Image Classification

开源AutoMIL自动化全切片图像分类流水线，默认设置下UBC-OCEAN达0.94、PCam达0.99 ROC-AUC。

[阅读原文](https://arxiv.org/abs/2610.32452)

## 内容

arXiv:2610.32452v1 Announce Type: cross
Abstract: Developing multiple instance learning pipelines for the classification of whole-slide images involves many interdependent design decisions and expertise in both pathology and machine learning. We present AutoMIL, an open-source framework that applies principles from the field of automated machine learning to tackle this task by automating integral pipeline steps, such as preprocessing, training and evaluation. In a benchmark evaluation with default settings, AutoMIL reached ROC-AUC scores of 0.94 on UBC-OCEAN, 0.99 on PCam and 0.93-0.96 on a TCGA-NSCLC subset, comparable to specialised pipelines in related work. Ensembling mainly improved performance on imbalanced data, showing that an automated pipeline must adapt to dataset characteristics. AutoMIL thus provides an accessible baseline for whole-slide image classification without manual pipeline configuration.
