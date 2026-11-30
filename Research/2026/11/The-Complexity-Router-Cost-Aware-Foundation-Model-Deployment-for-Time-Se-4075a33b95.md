---
title: "The Complexity Router: Cost-Aware Foundation Model Deployment for Time Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.24381"
tags: ["Complexity Router", "时间序列", "成本路由"]
---

# The Complexity Router: Cost-Aware Foundation Model Deployment for Time Series Forecasting

提出预推理复杂度路由器，按序列特征选择时序基础模型或轻量专家以降低成本。

[阅读原文](https://arxiv.org/abs/2605.24381)

## 内容

arXiv:2605.24381v2 Announce Type: replace-cross
Abstract: Foundation models (FMs) for time series forecasting offer zero-shot generalization, but their inference cost can be significantly higher than that of lightweight supervised specialists, and practitioners lack guidance on when that cost is justified. We introduce the Complexity Router, a pre-inference router that assigns each series to an FM or to a specialist using four features of its history: spectral entropy, coefficient of variation, seasonal autocorrelation and trend strength. No model is run at routing time. The FM and the specialist are chosen on a calibration split before deployment, and we report results on held-out series over 100 repeated calibration and holdout splits, with each model trained once. On M4 Daily, where the FM and a linear specialist are close in accuracy, a 1-of-4 vote rule improves on always-FM (MASE 1.179 against 1.206) while sending only 31.6% of series to the FM, and does so in all 100 repeated routing splits. A logistic regression on the same features matches it at equal FM share on M4 and beats it at equal share in 93% of splits on a mixed Traffic and M4 portfolio. With the router's own overhead counted, savings appear once the FM costs more than roughly 11 times a specialist call. An oracle ranking bounds the remaining headroom.
