---
title: "OutageDiT: A Foundation Model for Power Outage Forecasting and Scenario Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.01896"
tags: ["OutageDiT", "停电预测", "情景生成"]
---

# OutageDiT: A Foundation Model for Power Outage Forecasting and Scenario Generation

用条件编码器与flow matching浅层解码器生成七天停电轨迹，支持点预测、不确定性量化与零样本跨区迁移。

[阅读原文](https://arxiv.org/abs/2609.01896)

## 内容

arXiv:2609.01896v2 Announce Type: replace-cross
Abstract: Power-outage planning requires scenarios before an event occurs. These scenarios must represent uncertainty in magnitude, timing, and duration while preserving temporal dependence. However, severe events are rare, and data from any single region contain few examples of extreme outage and restoration patterns. To address this challenge, we introduce OutageDiT, a foundation model for generating seven-day outage trajectories at 15-minute resolution, trained on outage and weather records across the United States. Specifically, a condition encoder processes historical context and known future covariates once per forecast, and a shallow flow-matching decoder reuses the resulting horizon-aligned states to sample complete outage trajectories. This enables point forecasting, uncertainty quantification, and conditional scenario generation within one deep generative model. Across outage forecasting benchmarks, OutageDiT improves forecast accuracy and scenario quality over strong baselines and supports zero-shot transfer to held-out regions. Together, these results position conditional outage scenario generation as a bridge from outage forecasting to operational planning under uncertainty.
