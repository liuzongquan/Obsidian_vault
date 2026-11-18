---
title: "Regularizing patch contributions across domain and category shifts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.12766"
tags: ["PatchGen", "patch权重", "域偏移"]
---

# Regularizing patch contributions across domain and category shifts

提出PatchGen学习图像条件化patch软权重并正则化其贡献，提升域与类别偏移下的视觉分类表现。

[阅读原文](https://arxiv.org/abs/2608.12766)

## 内容

arXiv:2608.12766v2 Announce Type: replace
Abstract: Visual classification under domain and category shifts requires identifying which image regions provide transferable evidence. Domain alignment alone can retain context that is stable across source domains yet redundant for prediction, while new categories may require different local distinctions. We propose PatchGen to learn image-conditioned soft patch weights and regularize their contributions to the task representation. Low-score suppression acts directly on the weights, while selected-confidence and class-conditional compactness objectives shape the aggregated features using available labels or host-generated pseudo-labels. An oracle predictive-subset analysis characterizes information preservation, complexity upper bounds, and sensitivity to selection error under explicit assumptions. Experiments on natural and histopathological image benchmarks across all three shift settings show that PatchGen improves average performance over matched-backbone baselines in most evaluated configurations, enhances generalization to unknown classes, and remains competitive with vision-language methods without text supervision.
