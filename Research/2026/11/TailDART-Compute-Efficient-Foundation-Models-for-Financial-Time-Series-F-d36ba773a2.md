---
title: "TailDART: Compute-Efficient Foundation Models for Financial Time-Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09176"
tags: ["TailDART", "时序基础模型", "金融预测"]
---

# TailDART: Compute-Efficient Foundation Models for Financial Time-Series Forecasting

论文提出 268 万参数的金融时序基础模型 TailDART，用分组查询注意力把推理速度最多提升 48.1%。

[阅读原文](https://arxiv.org/abs/2611.09176)

## 内容

arXiv:2611.09176v1 Announce Type: new
Abstract: Although time-series foundation models (TSFMs) achieve strong zero-shot transferability across high-information-density physical systems, applying overparameterized TSFMs to quantitative finance is fundamentally constrained by low signal-to-noise ratios, non-stationarity, and prohibitive autoregressive decoding latency. To reconcile representation learning with institutional operational constraints, this study presents TailDART, a dense 2.68 million-parameter foundation model engineered for financial time-series forecasting. By integrating grouped-query attention into a lightweight backbone, the architecture drastically reduces Key-Value cache memory bandwidth overhead, achieving major inference acceleration (up to 48.1%) over prevailing state-of-the-art TSFMs to enable low-latency, high-throughput streaming execution. Furthermore, multi-asset benchmarks across varying temporal resolutions show that a compact model can remain competitive for market forecasting: TailDART matches the predictive fidelity of substantially larger baselines while demonstrating superior error resilience in high-volatility regimes.
