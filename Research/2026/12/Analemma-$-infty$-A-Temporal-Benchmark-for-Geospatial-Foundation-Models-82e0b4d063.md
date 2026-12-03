---
title: "Analemma $\\infty$: A Temporal Benchmark for Geospatial Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34240"
tags: ["Analemma", "时序基准", "地理空间基座模型"]
---

# Analemma $\infty$: A Temporal Benchmark for Geospatial Foundation Models

构建含六个数据集的卫星时序基准Analemma，采用冻结编码器协议评测地理空间基座模型，TESSERA综合排名第一。

[阅读原文](https://arxiv.org/abs/2611.34240)

## 内容

arXiv:2611.34240v2 Announce Type: replace
Abstract: Satellite time series capture how land surfaces change over time. Pixel-wise temporal foundation models read a year of satellite observations per pixel, yet public benchmarks lack a temporal axis or subsample it to a few dates. We introduce Analemma, a temporal benchmark of six datasets that carry every 10 and 20 m Sentinel-2 band and a time series spanning a growing season, completed where their releases omit geometry, dates, or cloud masks. One frozen-encoder protocol evaluates all models across label ratios and three seeds, with two baselines without pretraining. The TESSERA model ranks first overall. A from-scratch model on monthly composites outranks every foundation model except OlmoEarth v1.3-Base, suggesting that temporal input explains most of the performance. Three evaluation choices left unstated by the source publications each shift TESSERA v1 by 7.6 to 18.6 mIoU, against top-two gaps of 0.6 to 2.8. Data, harness and leaderboard will be publicly released soon.
