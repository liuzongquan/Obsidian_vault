---
title: "One2multi Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35696"
tags: ["one2multi", "单目标学习", "多任务视觉"]
---

# One2multi Learning

提出one2multi学习设定与基准，用单目标标注图像完成多目标场景的多类视觉任务。

[阅读原文](https://arxiv.org/abs/2611.35696)

## 内容

arXiv:2611.35696v1 Announce Type: cross
Abstract: Training models to perform visual tasks typically requires task-specific annotations, which become increasingly costly to collect as scene complexity grows. Inspired by humans' ability to acquire visual knowledge from a few single-object examples, we introduce \textbf{one2multi learning}: learning from single-object images with category labels to perform multiple visual tasks in multi-object scenes. To evaluate this capability, we establish a related benchmark comprising an unlabeled single-object base dataset, a few-shot training set of synthetic single-object images with category labels, and multi-object validation and test sets with task-specific annotations. The benchmark covers multi-label image classification, object detection, semantic segmentation, and instance segmentation. To provide a reference for this benchmark, we propose a unified baseline that decouples class-agnostic localization from category recognition. The localization component identifies class-agnostic object regions, while the classification component assigns categories using knowledge acquired from labeled single-object examples. This modular design accommodates new categories by updating category knowledge without retraining the model or modifying the localization component. Together, the benchmark and baseline provide a foundation for future research on one2multi learning. Code and data are available at https://github.com/t1anhen9/one2multi-learning.
