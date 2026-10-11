---
title: "Sera: Semantic Representation Aggregation for Reliable and Interpretable Battery Health Forecasting"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 73
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11567"
tags: ["Sera", "电池健康预测", "语义聚合"]
---

# Sera: Semantic Representation Aggregation for Reliable and Interpretable Battery Health Forecasting

提出Sera语义表示聚合框架，将规则与LLM提取的退化语义与时序模型门控融合，预测误差最多降37.3%。

[阅读原文](https://arxiv.org/abs/2610.11567)

## 内容

arXiv:2610.11567v1 Announce Type: cross
Abstract: Battery state of health (SoH) forecasting is important for battery management, but remains challenging due to nonlinear degradation and heterogeneity across batteries. Existing data-driven approaches primarily use temporal models to learn from numerical battery time series, and higher-level degradation characteristics are often not explicitly represented. These characteristics, however, can provide degradation guidance to support reliable forecasting and make the influence of degradation more interpretable. In this paper, we propose \textsc{Sera}, a \underline{se}mantic \underline{r}epresentation \underline{a}ggregation framework that complements temporal modelling with degradation semantics. Guided by battery domain expertise, \textsc{Sera} extracts degradation semantics from time series and constructs two complementary representations using rule-based knowledge and LLM-based interpretation. The representations are independently encoded and integrated with the representation learned by temporal models through gated aggregations. Experiments on the mainstream benchmark across multiple prediction horizons and different temporal models show that \textsc{Sera} consistently improves forecasting performance, achieving up to a 37.3\% reduction in prediction error over the temporal baseline and enhanced generalizability. Counterfactual analysis examines how forecasts respond to changes in degradation semantics to assess interpretability. The results show that prediction responses are consistent with the meanings of key degradation descriptors across tested horizons. Together, these findings demonstrate that structured degradation semantics and effective aggregation can improve forecasting accuracy and support reliable and interpretable battery health forecasting for advanced battery management.
