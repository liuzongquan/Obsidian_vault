---
title: "EventSSM: Causal Spatial-State Modelling for Asynchronous Events Event-Depth Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31720"
tags: ["EventSSM", "事件相机", "深度估计"]
---

# EventSSM: Causal Spatial-State Modelling for Asynchronous Events Event-Depth Estimation

提出因果空间状态框架EventSSM，用递归记忆按时间顺序更新事件包并几何投影到参考时刻监督，多项深度误差指标优于既有事件深度方法。

[阅读原文](https://arxiv.org/abs/2611.31720)

## 内容

arXiv:2611.31720v1 Announce Type: cross
Abstract: Event cameras report asynchronous brightness changes, yet metric-depth supervision is typically available only at sparsely sampled reference timestamps. Aggregating events into frame-like representations simplifies learning but can obscure the fine-grained temporal structure of the original event stream. We introduce EventSSM, a causal spatial-state framework for event-associated metric-depth estimation using a recurrent memory updated by chronological event packets. To bridge asynchronous predictions and frame-time supervision, predicted event depths are geometrically transported using calibrated camera poses and differentiably rendered at reference timestamps. Benchmark evaluations demonstrate improvements over established event-depth methods across multiple depth-error measures. Controlled ablations further examine cross-modal initialization, temporal recurrence, individual state, readout, and supervision components, and packet subdivision. Together, these findings establish EventSSM as an effective framework for causal event-associated metric-depth estimation, combining persistent spatial context with physically timed state retention.
