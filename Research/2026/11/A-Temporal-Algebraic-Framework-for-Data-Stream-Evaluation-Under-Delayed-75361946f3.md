---
title: "A Temporal Algebraic Framework for Data Stream Evaluation Under Delayed Labels and Distribution Shifts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21914"
tags: ["数据流评估", "延迟标签", "先验漂移"]
---

# A Temporal Algebraic Framework for Data Stream Evaluation Under Delayed Labels and Distribution Shifts

提出面向数据流的代数评估框架，用指数衰减/滑窗加权混淆矩阵，监测无先验坐标分离标签漂移与概念漂移，并用Lean 4校验25条命题。

[阅读原文](https://arxiv.org/abs/2611.21914)

## 内容

arXiv:2611.21914v1 Announce Type: cross
Abstract: In data streams, labels often arrive late or only for some instances, class prevalence drifts, and rare classes vanish from short windows. Standard evaluation then confuses a degraded decision boundary with a change in prevalence, and is biased when labels are delayed or selected by the model. We extend an algebraic framework that obtains pooled (micro) and per-class (macro) measures from one confusion matrix to streams, weighting the counts in time by exponential fading or a sliding window; the update costs O(m^2) per step, whatever the stream length, and each pooled measure stays a weighted combination of the per-class ones. Delayed and selective feedback enter as an observation mask: until its label arrives, an instance is counted with the model's calibrated class probabilities, and the bias of this interim estimate is driven by their calibration error. Audited conventions report no value for a class without verified instances. We separate prior shift from concept drift by monitoring prior-free coordinates (recall and specificity) and attribute a change in a measure to the two sources with a first-order Jacobian decomposition. On synthetic streams and four real datasets, a detector on these coordinates with a memory per class raises no excess false alarms under label shift, unlike the Jacobian alarm and error-rate detectors. The correction for delayed labels recovers recall in some real settings and is only partial for precision, specificity and F1. Twenty-five statements are checked in Lean 4, and the code is in the aggmetrics package.
