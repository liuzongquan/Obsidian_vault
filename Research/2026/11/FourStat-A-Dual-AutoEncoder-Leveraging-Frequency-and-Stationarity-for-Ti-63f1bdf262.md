---
title: "FourStat: A Dual AutoEncoder Leveraging Frequency and Stationarity for Time Series Anomaly Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32714"
tags: ["FourStat", "时间序列", "异常检测"]
---

# FourStat: A Dual AutoEncoder Leveraging Frequency and Stationarity for Time Series Anomaly Detection

提出双自编码器框架FourStat，结合频域与平稳性建模，并引入Perfect Point评价指标。

[阅读原文](https://arxiv.org/abs/2611.32714)

## 内容

arXiv:2611.32714v1 Announce Type: cross
Abstract: While numerous studies have focused on multivariate time series anomaly detection, many existing methods perform poorly or are not directly applicable to univariate settings. We introduce FourStat, a dual-model framework for univariate time series anomaly detection that combines two complementary approaches. The Fourier Autoencoder (FAE) captures global patterns like seasonality through frequency-domain analysis, while the Stationary Autoencoder (SAE) focuses on local structures by enforcing statistical stationarity. We also propose a new evaluation metric called Perfect Point that assesses whether perfect F1-scores can be achieved directly from anomaly scores, eliminating thresholding subjectivity. Results demonstrate that FourStat outperforms existing baselines, particularly on challenging anomaly types, while the new metric provides clearer insights into model performance gaps and advantages.
