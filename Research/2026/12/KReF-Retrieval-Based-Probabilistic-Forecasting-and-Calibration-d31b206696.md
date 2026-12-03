---
title: "KReF: Retrieval-Based Probabilistic Forecasting and Calibration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.06748"
tags: ["KReF", "时间序列", "分位数校准"]
---

# KReF: Retrieval-Based Probabilistic Forecasting and Calibration

提出免梯度检索式概率预测系统KReF，用成熟残差校正分位数，七个数据集区间分数降低2.47-13.65%。

[阅读原文](https://arxiv.org/abs/2608.06748)

## 内容

arXiv:2608.06748v2 Announce Type: replace-cross
Abstract: Historical analogs give a simple way to represent plausible futures in time series forecasting.Meanwhile feedback-based online calibration of multi-horizon forecasts may be complicated by delayed feedback. We present KReF, a gradient-free system that retrieves historical trajectories and corrects their marginal quantiles using matured boundary residuals matched to the issued forecast.A rolling memory combines lead-binned retrieval mechanism and a mixture of local and globally pooled empirical residual distributions. In a recurrent two-state model, we derive a fnite-period risk separation that characterizes when the tracking cost of delayed feedback outweighs the estimation cost of conditional residual retrieval. Across seven multivariate datasets at horizons 96 and 720,fxed KReF achieves mean paired relative interval-score reductions of 2.47-13.65% across four matched feedback controllers. Its mean absolute coverage error at nominal 90% is 1.26 percentage points. Within horizon 720, the mean relative score reduction against each of the four feedback controllers increases from the frst to the fnal 180 leads. Although a separately trained PatchTST quantile forecaster achieves lower mean interval scores, applying our calibrator to its predictions reduces the 90% coverage error from 4.54 to 1.48 percentage points across nine transfer tasks, with a mean relative interval-score increase of only 0.40%.
