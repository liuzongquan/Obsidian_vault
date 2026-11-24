---
title: "DeCo: Decoupled Traffic State Modeling with Cross-Variable Coordination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28685"
tags: ["交通预测", "DeCo", "跨变量协调"]
---

# DeCo: Decoupled Traffic State Modeling with Cross-Variable Coordination

论文提出解耦式交通状态建模框架DeCo，在四个PeMS数据集上各变量MAE均为最低。

[阅读原文](https://arxiv.org/abs/2611.28685)

## 内容

arXiv:2611.28685v1 Announce Type: new
Abstract: Accurate forecasts of traffic flow, occupancy, and speed are essential for congestion management and travel planning. These variables exhibit distinct spatiotemporal patterns, and their coupled dynamics characterize the evolution of traffic conditions, such as the onset and dissipation of congestion. Existing methods often either neglect this coupling or struggle to capture the distinct dynamics of all three variables within a unified model. In this paper, we propose DeCo, a decoupled traffic state modeling framework with cross-variable coordination for forecasting flow, occupancy, and speed. Specifically, DeCo first trains a dedicated forecaster for each variable to specialize in its unique spatiotemporal dynamics. It then estimates a residual correction for each forecast by jointly leveraging the predicted trajectories and recent observations of all three variables, thereby exploiting cross-variable coupling and mitigating systematic prediction errors. We extend the flow-only PeMS03 and PeMS07 benchmarks to all three variables on their original sensors and release the aligned data. Experiments on PeMS03, PeMS04, PeMS07, and PeMS08 show that DeCo achieves the lowest mean absolute error for every variable on every dataset, up to 4.9% below RAGC, the strongest baseline. Code is available at https://github.com/lixus7/DeCo.
