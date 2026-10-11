---
title: "AdaCast: Conditional Parameter Generation for Adaptive Time Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12240"
tags: ["AdaCast", "时间序列", "参数生成"]
---

# AdaCast: Conditional Parameter Generation for Adaptive Time Series Forecasting

提出AdaCast条件参数生成框架，为冻结时间序列基础模型生成输入特定低秩更新。

[阅读原文](https://arxiv.org/abs/2610.12240)

## 内容

arXiv:2610.12240v1 Announce Type: cross
Abstract: Time-series foundation models (TSFMs) have achieved strong forecasting performance across domains. However, most adaptation methods remain static. Existing all-in-one methods learn a single set of dataset-level parameter updates and apply the same adapted model to every input. As a result, they cannot adapt the model parameters to the temporal patterns, seasonality and dynamics of each input time series. This limits their ability to produce forecasts that are tailored to heterogeneous inputs. To address this limitation, we propose AdaCast, a conditional parameter generation framework for time-series forecasting. AdaCast uses a generator to produce input-specific low-rank parameter updates for a frozen pretrained TSFM. These updates adapt the model to each input during both training and inference. Across six public benchmarks, AdaCast consistently outperforms static adaptation baseline in in-domain forecasting and improves zero-shot generalization to held-out datasets across domains. These results demonstrate that conditional parameter generation provides an effective approach for adaptive forecasting.
