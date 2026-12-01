---
title: "CRISP: Skeleton-Aware Conformal Regions for Reliable Human Motion Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41122"
tags: ["CRISP", "共形预测", "人体运动"]
---

# CRISP: Skeleton-Aware Conformal Regions for Reliable Human Motion Prediction

提出CRISP共形预测框架，为3D人体运动预测给出骨骼感知且有限样本覆盖的预测区域。

[阅读原文](https://arxiv.org/abs/2611.41122)

## 内容

arXiv:2611.41122v1 Announce Type: new
Abstract: Human motion prediction supports risk-aware decision-making in safety-critical applications such as human-robot collaboration. However, existing methods primarily emphasize predictive accuracy or motion diversity, neither of which can provide statistically guaranteed uncertainty bounds for assessing prediction reliability and mitigating potential risks. In this paper, we propose CRISP, a model-agnostic conformal prediction framework for uncertainty quantification in 3D human motion forecasting. This formulation transforms a pretrained motion predictor into a calibrated set-valued predictor, yielding compact prediction regions for the entire future motion without retraining. Under the stated assumptions, the resulting regions provide a finite-sample guarantee of simultaneous coverage across all body joints and future time steps. Spatially, we integrate skeletal topology priors with empirical prediction errors to construct geometry-aware uncertainty regions that capture inter-joint dependencies and reduce conservatism. Temporally, we employ copula-based calibration to exploit dependencies across forecasting horizons and jointly calibrate prediction regions without specifying a parametric error distribution. Experiments on four datasets demonstrate that CRISP achieves empirical joint coverage close to the target level while producing more compact prediction regions than representative conformal prediction baselines.
