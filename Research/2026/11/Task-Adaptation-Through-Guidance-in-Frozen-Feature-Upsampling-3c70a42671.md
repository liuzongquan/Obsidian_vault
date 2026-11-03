---
title: "Task Adaptation Through Guidance in Frozen Feature Upsampling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02854"
tags: ["冻结特征上采样", "空间引导", "稠密预测"]
---

# Task Adaptation Through Guidance in Frozen Feature Upsampling

通过readout-null干预比较上采样前后适配，指出空间引导而非特征值是稠密预测提升的关键。

[阅读原文](https://arxiv.org/abs/2611.02854)

## 内容

arXiv:2611.02854v1 Announce Type: new
Abstract: Adapting features before upsampling can improve dense prediction, but the gains may arise from changes in feature values, spatial aggregation, or both. We investigate this ambiguity by comparing matched residual adapters before and after a frozen JAFAR upsampler under a shared parent. We construct a readout-null intervention that preserves a frozen linear classifier's coarse logits while allowing spatial attention weights to adapt. Guidance/value exchanges on trained models and retrained fixed-guidance controls test the utility of this adaptation route. In three-seed experiments on PASCAL Visual Object Classes (VOC) and Cityscapes, adaptation before upsampling improves mean intersection over union (mIoU) by 0.807 and 1.413 percentage points, respectively, over adaptation after upsampling. Across both datasets and the JAFAR and AnyUp upsamplers, readout-null adaptation produces mean gains of 1.379-1.987 points over the corresponding frozen linear baselines. Retrained controls further support the benefit of adaptive spatial guidance. These findings explain how dense predictions can improve despite unchanged coarse classifier outputs and identify spatial guidance as a useful target when adapting frozen feature upsampling systems.
