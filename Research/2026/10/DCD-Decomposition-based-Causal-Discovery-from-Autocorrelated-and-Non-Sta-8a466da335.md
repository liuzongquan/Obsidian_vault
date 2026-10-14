---
title: "DCD: Decomposition-based Causal Discovery from Autocorrelated and Non-Stationary Temporal Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.01433"
tags: ["因果发现", "时间序列分解", "非平稳"]
---

# DCD: Decomposition-based Causal Discovery from Autocorrelated and Non-Stationary Temporal Data

提出分解式因果发现框架，将时间序列拆为趋势季节残差并分别做因果分析，提升非平稳自相关数据恢复准确率。

[阅读原文](https://arxiv.org/abs/2602.01433)

## 内容

arXiv:2602.01433v3 Announce Type: replace-cross
Abstract: Multivariate time series in domains such as finance, climate science, and healthcare often exhibit long-term trends, seasonal patterns, and short-term fluctuations, complicating causal inference under non-stationarity and autocorrelation. Existing causal discovery methods typically operate on raw observations, making them vulnerable to spurious edges and misattributed temporal dependencies. We introduce a decomposition-based causal discovery framework that separates each time series into trend, seasonal, and residual components and performs component-specific causal analysis. Trend components are assessed using stationarity tests, seasonal components using kernel-based dependence measures, and residual components using constraint-based causal discovery. The resulting component-level graphs are integrated into a unified multi-scale causal structure. This approach isolates long- and short-range causal effects, reduces spurious associations, and improves interpretability. Across extensive synthetic benchmarks and real-world climate data, our framework more accurately recovers ground-truth causal structure than state-of-the-art baselines, particularly under strong non-stationarity and temporal autocorrelation.
