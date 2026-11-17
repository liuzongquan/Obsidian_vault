---
title: "Residual-Tail-Informed Flow Matching for Time Series Anomaly Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20334"
tags: ["时序异常检测", "Flow Matching", "残差尾部"]
---

# Residual-Tail-Informed Flow Matching for Time Series Anomaly Detection

提出残差尾部感知流匹配RT-FM，用潜变量尾部估计加权训练，7个基准上降低稀有正常窗口误报。

[阅读原文](https://arxiv.org/abs/2611.20334)

## 内容

arXiv:2611.20334v1 Announce Type: cross
Abstract: Time series anomaly detection (TSAD) models are often trained on nominal data using average-risk objectives, which emphasize dominant normal patterns. However, real time series can contain rare but valid nominal regimes that are underrepresented in the training distribution. We show that data-space flow matching can over-penalize such rare-normal windows and assign them anomaly scores comparable to those of true anomalies. To address this, we propose Residual-Tail-Informed Flow Matching (RT-FM), an unsupervised framework that uses a temporal variational autoencoder to estimate residual latent tailness and converts it into bounded, warmup-annealed weights for training a data-space flow matching model. Experiments on seven TSAD benchmarks show that RT-FM improves rare-normal coverage while preserving strong anomaly discrimination, substantially reducing false alarms on such windows and resulting in improved aggregate detection performance. The code is available at: https://github.com/trustAIoT/RT-FM\_time-series-anomaly
