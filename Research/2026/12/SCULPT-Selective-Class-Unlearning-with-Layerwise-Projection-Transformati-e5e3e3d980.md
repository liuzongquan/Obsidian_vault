---
title: "SCULPT: Selective Class Unlearning with Layerwise Projection Transformations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05678"
tags: ["SCULPT", "类别遗忘", "正交投影"]
---

# SCULPT: Selective Class Unlearning with Layerwise Projection Transformations

提出SCULPT层级投影变换实现类别级机器遗忘，同时降低中间表征中的可恢复性。

[阅读原文](https://arxiv.org/abs/2612.05678)

## 内容

arXiv:2612.05678v1 Announce Type: new
Abstract: Class-level machine unlearning aims to remove learned information about one or more target classes while preserving performance on the remaining classes. However, existing unlearning methods are commonly evaluated through output-level predictions, which may not reflect the information retained in intermediate representations. A model can stop predicting a forgotten class while its internal representations remain largely unchanged. In this work, we introduce Selective Class Unlearning with Layerwise Projection Transformations (SCULPT), a projection-based framework that addresses forgetting at both the output and representation levels without updating model parameters. SCULPT progressively applies orthogonal projections across depth, using an objective that rewards lower margins for target classes and penalizes changes to logits for retained classes. Across vision and vision-language settings, experiments on CIFAR-10 and ImageNet-1K show effective single- and multi-class unlearning, with strong forgetting and retention performance compared to existing methods. Beyond output-level forgetting, SCULPT reduces forget-class recoverability from intermediate representations, addressing a limitation of classifier-level unlearning.
