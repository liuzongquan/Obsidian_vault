---
title: "Differentiable Filtering for Inertial Odometry"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13517"
tags: ["DFIO", "惯性里程计", "可微滤波"]
---

# Differentiable Filtering for Inertial Odometry

提出DFIO，将误差状态卡尔曼滤波更新嵌入计算图联合训练，行人数据绝对位移误差较TLIO降13.2%。

[阅读原文](https://arxiv.org/abs/2611.13517)

## 内容

arXiv:2611.13517v1 Announce Type: cross
Abstract: Accurate inertial odometry is critical for autonomous systems but suffers from unbounded drift caused by the integration of sensor noise and biases. In approaches such as TLIO, neural pseudo-measurements are trained independently of their downstream filter. This paper introduces Differentiable Filtering for Inertial Odometry (DFIO), a learning framework that embeds the update stages of an error-state Kalman filter directly into a computational graph. Following standalone pre-training, DFIO jointly optimizes the displacement and covariance output heads using posterior-position supervision through differentiable measurement updates. The proposed system is validated on public pedestrian motion datasets featuring both calibrated and uncalibrated inertial measurements. Experimental results on a pedestrian dataset demonstrate that DFIO reduces mean absolute and one-second relative translation errors by 13.2% and 39.6% relative to the TLIO baseline, and by 7.7% and 17.4% relative to its pre-trained counterpart. Furthermore, evaluations on uncalibrated smartphone inertial data indicate that the proposed method effectively mitigates translational drift and maintains trajectory alignment under highly noisy sensor conditions. Source code will be made publicly available.
