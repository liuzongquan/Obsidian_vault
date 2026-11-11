---
title: "Causal Time Series Modeling of Supraglacial Lake Evolution in Greenland under Distribution Shift"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.15265"
tags: ["因果发现", "分布偏移", "遥感"]
---

# Causal Time Series Modeling of Supraglacial Lake Evolution in Greenland under Distribution Shift

提出RIC-TSC区域因果时间序列框架，用J-PCMCI+挖掘格陵兰冰湖演化预测因子，OOD准确率提升12.59%。

[阅读原文](https://arxiv.org/abs/2510.15265)

## 内容

arXiv:2510.15265v1 Announce Type: cross
Abstract: Causal modeling offers a principled foundation for uncovering stable, invariant relationships in time-series data, thereby improving robustness and generalization under distribution shifts. Yet its potential is underutilized in spatiotemporal Earth observation, where models often depend on purely correlational features that fail to transfer across heterogeneous domains. We propose RIC-TSC, a regionally-informed causal time-series classification framework that embeds lag-aware causal discovery directly into sequence modeling, enabling both predictive accuracy and scientific interpretability. Using multi-modal satellite and reanalysis data-including Sentinel-1 microwave backscatter, Sentinel-2 and Landsat-8 optical reflectance, and CARRA meteorological variables-we leverage Joint PCMCI+ (J-PCMCI+) to identify region-specific and invariant predictors of supraglacial lake evolution in Greenland. Causal graphs are estimated globally and per basin, with validated predictors and their time lags supplied to lightweight classifiers. On a balanced benchmark of 1000 manually labeled lakes from two contrasting melt seasons (2018-2019), causal models achieve up to 12.59% higher accuracy than correlation-based baselines under out-of-distribution evaluation. These results show that causal discovery is not only a means of feature selection but also a pathway to generalizable and mechanistically grounded models of dynamic Earth surface processes.
