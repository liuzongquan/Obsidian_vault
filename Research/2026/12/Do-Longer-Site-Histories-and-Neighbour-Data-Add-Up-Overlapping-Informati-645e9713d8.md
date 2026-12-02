---
title: "Do Longer Site Histories and Neighbour Data Add Up? Overlapping Information In Short-term Photovoltaic Forecasting and Sample-conditioned Input Gating"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01034"
tags: ["光伏预测", "时空交互", "输入门控"]
---

# Do Longer Site Histories and Neighbour Data Add Up? Overlapping Information In Short-term Photovoltaic Forecasting and Sample-conditioned Input Gating

用2x2x2因子实验证明光伏预测中站点历史与邻居数据收益不叠加，并提出样本级输入门控前端。

[阅读原文](https://arxiv.org/abs/2612.01034)

## 内容

arXiv:2612.01034v1 Announce Type: cross
Abstract: Short-term photovoltaic (PV) forecasters are routinely supplied with both longer site histories and additional neighbouring systems on the implicit assumption that their benefits combine additively. We test this assumption with a controlled 2 x 2 x 2 factorial design spanning history length, neighbour count and weather input count across six model families on two public benchmarks: GEFCom2014-Solar with de-accumulated ECMWF forecasts (365 test days) and 25 rooftop systems from the Ausgrid Solar Home archive (273 test days). On the two audited benchmarks, the time-space interaction is positive in the reported evaluation blocks, indicating that a longer history reduces forecast error less once neighbouring sites are available: across all six model families on GEFCom2014 with forecast origins spanning the day (0.10-0.69 percentage points (pp) of daytime nMAE, Holm-adjusted p < 0.01), and across four of six families on Ausgrid-25. In a learning-curve experiment, this overlap does not diminish with larger training sets for three of the four families tested, consistent with shared information rather than finite-sample estimation noise on the one-year training range evaluated here; channel-independent PatchTST is the main exception. We also evaluate a lightweight front end that reweights history blocks, neighbours and weather inputs per sample. While it improves each of four neural backbones over its validation-selected static input set (0.11-0.65pp on GEFCom2014; 0.16-0.45pp relative to full inputs on Ausgrid-25), a statically configured LightGBM remains the most accurate model on GEFCom2014, and a parameter-matched gate driven by raw observations performs as well as one driven by engineered physical indicators. Practically, the value of any candidate telemetry stream should be assessed jointly with the streams already in operation.
