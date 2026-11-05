---
title: "ARIDA - Active railway infrastructure dataset annotation using neural network predictions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05646"
tags: ["ARIDA", "铁路标注", "主动学习"]
---

# ARIDA - Active railway infrastructure dataset annotation using neural network predictions

提出ARIDA铁路基础设施半自动标注框架，用主动学习将人工标注工作量最多减少93%。

[阅读原文](https://arxiv.org/abs/2611.05646)

## 内容

arXiv:2611.05646v1 Announce Type: new
Abstract: Modern railway perception requires large comprehensive image datasets, but creating them is slowed by manual labeling, especially for track polylines and other complex infrastructure geometry. This paper presents the Active Railway Infrastructure Dataset Annotation framework, a railway-specific semi-automated pipeline that converts instance predictions from a mask scoring instance segmentation network into bounding-boxes, polygons, polylines, and paired polylines. To keep automatic track geometry annotation reliable without ground truth, it applies confidence thresholds and an unique contour-agreement quality score as an acceptance gate. An active learning loop ranks remaining images by uncertainty and adapts the number of manual queries per cycle. This is achieved through a novel quantity control mechanism, in which easy images are auto-accepted and human effort targets hard cases. Experiments on disjoint, diverse imagery and time-sequential, redundant imagery quantify effort reduction and accuracy trade-offs, achieving about two thirds reduction in the disjoint regime and up to 93% in the sequential regime. The study also provides guidance for initial label budgets and stopping to avoid over-annotation.
