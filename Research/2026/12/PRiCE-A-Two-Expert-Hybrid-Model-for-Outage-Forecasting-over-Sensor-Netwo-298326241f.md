---
title: "PRiCE: A Two-Expert Hybrid Model for Outage Forecasting over Sensor Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04273"
tags: ["PRiCE", "停电预测", "传感器网络"]
---

# PRiCE: A Two-Expert Hybrid Model for Outage Forecasting over Sensor Networks

提出PRiCE两专家混合模型，融合自回归与聚类残差回归预测停电。

[阅读原文](https://arxiv.org/abs/2612.04273)

## 内容

arXiv:2612.04273v1 Announce Type: cross
Abstract: We study weather-induced power outage forecasting as inference over a heterogeneous sensor network, in which spatially distributed outage sensors aggregate customer interruptions and a separate meteorological sensor network supplies weather covariates. The aggregated outage counts are zero-inflated and bursty, and on this task recurrent baselines and autoregressive baselines with weather inputs are often outperformed by a trivial predictor that returns zero on every time step. We propose PRiCE (Persistence and Residual Cluster-Expert), a two-stage architecture that exploits the sensor-network structure of the problem along two complementary directions. An autoregressive backbone for each sensor captures its temporal dynamics, and a gradient-boosted residual regressor pools weather information within behavioral clusters of sensors. The cluster expert is aggregated with the persistence value via a shifted geometric mean, motivated by the heavy-tailed conditional distribution of the outage counts. On Michigan and California outage datasets, PRiCE improves on multiple comparable models on both root-mean-squared error and mean absolute error in every experiment.
