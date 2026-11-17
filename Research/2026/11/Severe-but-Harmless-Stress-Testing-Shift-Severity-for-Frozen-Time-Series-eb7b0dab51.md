---
title: "Severe but Harmless: Stress-Testing Shift Severity for Frozen Time-Series Forecasters"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21562"
tags: ["时序基础模型", "分布偏移", "压力测试"]
---

# Severe but Harmless: Stress-Testing Shift Severity for Frozen Time-Series Forecasters

在三个交通数据集九种偏移上检验严重度指标，发现Wasserstein等度量无法可靠预测零样本时序模型的性能退化。

[阅读原文](https://arxiv.org/abs/2611.21562)

## 内容

arXiv:2611.21562v1 Announce Type: cross
Abstract: Zero-shot time-series foundation models (TSFMs) have become attractive alternatives to task-specific models because they handle diverse downstream tasks, including anomaly detection and forecasting, without per-series training. However, time-series data undergo distribution shifts, and the dissimilarity between two regimes is commonly scored with statistical measures such as Wasserstein-1, where a higher score is read as a more severe shift. In systematic experiments using three established severity measures on nine regime shifts from three standard traffic datasets, we show that these measures do not reliably predict degradation for instance-normalized TSFMs. The regimes rated most severe are not the regimes that degrade the models most, and degradation reaches 29% in the lowest-scoring regime. In most cases, the audit shows no positive relationship between measured severity and model degradation. We provide an equivariance-based stress-testing analysis that explains why severity readings can become decoupled from model degradation.
