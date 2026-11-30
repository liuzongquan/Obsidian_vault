---
title: "Albedo Drift: Measuring the Illumination-Dependent Error of Intrinsic Image Decomposition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37510"
tags: ["反照率漂移", "本征分解", "光照不变性"]
---

# Albedo Drift: Measuring the Illumination-Dependent Error of Intrinsic Image Decomposition

提出反照率漂移指标直接衡量光照变化下的稳定性，指出优化该不变性会抬高真值与重光照误差。

[阅读原文](https://arxiv.org/abs/2611.37510)

## 内容

arXiv:2611.37510v1 Announce Type: cross
Abstract: Intrinsic image decomposition recovers from one photograph an albedo layer that should not change when the lighting changes. The standard benchmarks never test this: they score one photograph under one light. We measure the property directly. Albedo drift is the variation of the predicted albedo across photographs of one scene under different lighting, divided by that of the photographs: a correct albedo scores zero, copying the photograph scores one. On 30 multi-illumination scenes the learned models keep 0.19-0.44 of the photograph's change; on indoor renders with ground truth under two lightings, 0.30-0.81; on time-lapse video, more. Drift is only a necessary condition, since a flat albedo is perfectly invariant, so we add a contrast-matched form and a ground-truth anchor. The anchor shows that the drift numerator is a ground-truth-free surrogate of the illumination-dependent component of the albedo error, which for the published models is 3-16 percent of that error on the renders and 6-28 percent on lab objects under ten directional lights. Across operating points including adapters and fine-tunes that apply a cross-illumination consistency loss to a trained model, lower drift accompanies higher ground-truth error (rank correlation -0.82 on 19 and -0.75 on 18 points): the objective lowers the ratio by flattening the albedo, raising ground-truth and relighting error up to four-fold. The contrast-matched form is positively correlated (0.79 and 0.87). Invariance should be measured with contrast and fidelity, never optimized alone.
