---
title: "ROAR: Retrieval Opportunity-Aware Refinement for Zero-Shot Time Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.24911"
tags: ["ROAR", "时序预测", "检索增强"]
---

# ROAR: Retrieval Opportunity-Aware Refinement for Zero-Shot Time Series Forecasting

提出ROAR框架，按基础预测难度与检索候选增益加权训练，零样本时序预测在七个基准取得最低平均MSE。

[阅读原文](https://arxiv.org/abs/2605.24911)

## 内容

arXiv:2605.24911v2 Announce Type: replace-cross
Abstract: Retrieval augmentation provides time series forecasters with historical continuations, yet even candidates that outperform the base forecast may fail to improve the final prediction. We propose ROAR, a Retrieval Opportunity-Aware Refinement framework for zero-shot time series forecasting. To better exploit these improvement opportunities, its training objective allocates additional emphasis across queries based on base-forecast difficulty and the relative improvement offered by retrieved candidates. Using this objective, ROAR first learns to aggregate aligned historical candidates and uses a learned gate to control their correction strength against a fixed base forecaster. It then jointly calibrates the forecasting module and gate to coordinate their contributions, while anchoring the combined prediction to the first-stage refined output. We derive exact decompositions of refinement gains and the opportunity-weighted training loss, and characterize additional gains from joint calibration under a local linearization. Experiments on seven benchmarks show that ROAR achieves the lowest average MSE among the compared methods. Further evaluations demonstrate average forecasting improvements across multiple backbone families and retrieval-augmented forecasters.
