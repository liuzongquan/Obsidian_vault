---
title: "Ensemble Modeling for Time Series Forecasting: an Adaptive Robust Optimization Approach"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2304.04308"
tags: ["ARO", "集成预测", "时间序列"]
---

# Ensemble Modeling for Time Series Forecasting: an Adaptive Robust Optimization Approach

用自适应鲁棒优化构建权重随时间调整的时序集成，实测RMSE比事后最优成员好16-26%。

[阅读原文](https://arxiv.org/abs/2304.04308)

## 内容

arXiv:2304.04308v2 Announce Type: replace-cross
Abstract: Accurate time-series forecasting is critical for many problems involving temporal data. Ensemble modeling is a well-established technique that leverages multiple predictive models to improve accuracy and robustness, since a single predictor's performance can vary widely due to shifts in the underlying data distribution. This paper proposes a new methodology for building robust ensembles of time series forecasting models. Our approach uses Adaptive Robust Optimization (ARO) to construct a linear regression ensemble whose model weights adapt over time. We demonstrate the effectiveness of our method through synthetic experiments covering eight disturbance scenarios, from no drift to abrupt regime shifts, and real-world applications, including air pollution management, energy consumption forecasting, and tropical cyclone intensity forecasting. In the real-world applications, our adaptive ensembles outperform the best ensemble member in hindsight by 16-26% in root mean square error (RMSE) and 14-28% in conditional value at risk at the 15% level and improve over the other ensemble methods we compare on most metrics. In the synthetic experiments, they have lower mean RMSE than a rolling-ridge comparator in seven of the eight scenarios, significantly in four, while an abrupt regime shift that first appears after model selection remains a limitation.
