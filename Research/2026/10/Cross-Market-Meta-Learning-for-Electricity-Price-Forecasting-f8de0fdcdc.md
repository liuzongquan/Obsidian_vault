---
title: "Cross-Market Meta-Learning for Electricity Price Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17387"
tags: ["MetaGrid", "电价预测", "元学习"]
---

# Cross-Market Meta-Learning for Electricity Price Forecasting

提出MetaGrid拓扑感知Transformer跨市场元训练，在五个美国ISO上平均MAE比最佳基线低3.1%。

[阅读原文](https://arxiv.org/abs/2610.17387)

## 内容

arXiv:2610.17387v1 Announce Type: cross
Abstract: Day-ahead (DA) electricity price forecasting is usually posed per market, with a separate model fitted to each grid's own history. This caps accuracy: statistical and tree-based baselines saturate, while higher-capacity sequence models need more training data than a single market's few years of hourly prices can supply. Such methods also treat each node as an independent series, discarding the spatial dependencies induced by network topology and congestion. Because price formation across independent system operators (ISOs) is driven by shared physics and largely common market design, we instead treat cross-market history as a pretraining corpus. We present MetaGrid, a topology-aware transformer, meta-trained across markets so that a single zone-count-independent parameter set adapts to an unseen grid. On a leak-free benchmark of five U.S. ISOs, where every model receives the same prices, DA load forecasts and calendar features, MetaGrid attains the lowest average MAE, improving on the best baseline by 3.1\% and on the same architecture trained from scratch by 7.7\%.
