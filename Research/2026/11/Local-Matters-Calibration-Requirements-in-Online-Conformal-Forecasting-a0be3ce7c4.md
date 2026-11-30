---
title: "Local Matters: Calibration Requirements in Online Conformal Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37953"
tags: ["LACI", "共形预测", "局部校准"]
---

# Local Matters: Calibration Requirements in Online Conformal Forecasting

提出LACI在ACI递归中纳入局部覆盖误差，理论显示分布突变时修正更强，九个能源数据集改善局部校准。

[阅读原文](https://arxiv.org/abs/2611.37953)

## 内容

arXiv:2611.37953v1 Announce Type: cross
Abstract: This paper emphasizes the significance of the Local Calibration Requirement (LCR) for probabilistic forecasting models used in real-time, risk-aware decision support. We first formalize different granularities of calibration requirements for probabilistic forecasting models and analyze existing models through the lens of these requirements. We show that, while Adaptive Conformal Inference (ACI) meets the global calibration requirement, it satisfies the LCR only to a limited extent, particularly under sudden distribution shifts. However, operational decisions are made over short time local operational windows, during which Prediction Intervals (PIs) may fail repeatedly even when the long-run coverage is on target. It necessitates the adoption of local evaluation metrics that quantify how often, and how severely, PIs fail within operating windows. Motivated by this analysis, we propose Locally Adaptive Conformal Inference (LACI), a simple modification of the ACI recursion that incorporates local coverage errors into its weighting mechanism to improve local calibration. We derive theoretical results showing that, under abrupt changes in the data distribution, LACI applies a stronger corrective update than ACI and hence can improve the calibration within operational local window. Extensive experiments on nine real-world energy datasets show that LACI improves the local calibration of ACI and its variants, along with a case study that shows that this improvement translates into lower operational costs in energy application.
