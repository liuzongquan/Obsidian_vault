---
title: "When Time Series Foundation Models Fail Under Cross-Channel Dependence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39397"
tags: ["时间序列基础模型", "跨通道依赖", "预测"]
---

# When Time Series Foundation Models Fail Under Cross-Channel Dependence

检验多变量时间序列基础模型对跨通道信息的利用，发现有用关系未被稳定反映，冗余输入仍影响预测且协变量误差损害区间。

[阅读原文](https://arxiv.org/abs/2611.39397)

## 内容

arXiv:2611.39397v1 Announce Type: cross
Abstract: Multivariate time series foundation models (TSFMs) can access related series and covariates, but whether their forecasts reliably reflect the predictive value of cross-channel information remains unclear. We examine how TSFMs use cross-channel information through controlled synthetic experiments and real-world forecasting tasks. Our analysis covers cross-channel temporal relationships, dependence structures among observed channels, and the effects of known-future conditioning and covariate reliability. Useful cross-channel relationships are not consistently reflected in forecasts, while redundant or conditionally irrelevant inputs can still influence predictions. Statistical baselines fitted to the same observed contexts recover the relationships that the models underuse, indicating that these shortfalls reflect limited use of available information rather than its absence. On real-world tasks, conditioning on each model's own median covariate forecasts increases quantile loss and reduces interval coverage. Propagating covariate uncertainty recovers much of this loss, but not all. Together, these findings reveal model-dependent limitations in exploiting temporal dependencies, combining information across channels, and producing reliable forecasts under covariate uncertainty.
