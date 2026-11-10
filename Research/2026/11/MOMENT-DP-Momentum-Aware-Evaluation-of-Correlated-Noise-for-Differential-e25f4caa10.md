---
title: "MOMENT-DP: Momentum Aware Evaluation of Correlated Noise for Differentially Private Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11457"
tags: ["MOMENT-DP", "差分隐私", "动量优化"]
---

# MOMENT-DP: Momentum Aware Evaluation of Correlated Noise for Differentially Private Training

MOMENT-DP用优化器传递算子建模相关隐私噪声传播，发现仅改变动量即可导致隐私机制排序反转。

[阅读原文](https://arxiv.org/abs/2611.11457)

## 内容

arXiv:2611.11457v1 Announce Type: cross
Abstract: Temporally correlated noise can substantially improve the utility of differentially private optimization, yet candidate mechanisms are commonly designed or evaluated using only partial information about the optimization process, such as workload structure, learning-rate schedules, or local curvature. We study whether persistent optimizer state provides additional information that can change the relative utility of privacy-valid correlated-noise mechanisms.
We introduce MOMENT-DP, an optimizer-state-aware framework that models how temporally correlated privacy noise propagates through momentum-based optimization. For locally quadratic objectives, MOMENT-DP expresses privacy-induced final loss through an optimizer transfer operator that jointly captures curvature, learning-rate scheduling, momentum, and temporal noise covariance. NoiseCurve's curvature-aware quadratic criterion is recovered exactly as the zero-momentum, constant-learning-rate special case.
Changing only momentum while holding curvature, schedule, privacy calibration, and candidate mechanisms fixed induces genuine mechanism-ranking reversals. The effect persists outside exact quadratic dynamics in per-example-clipped private logistic regression, while remaining unresolved in the neural regime we study. These results establish optimizer state as an under-modeled, decision-relevant axis in evaluating temporally correlated privacy noise.
