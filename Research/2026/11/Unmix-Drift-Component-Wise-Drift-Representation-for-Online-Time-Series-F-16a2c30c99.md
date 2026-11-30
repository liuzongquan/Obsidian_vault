---
title: "Unmix Drift: Component-Wise Drift Representation for Online Time Series Forecasting under Delayed Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37305"
tags: ["Unmix Drift", "概念漂移", "时序预测"]
---

# Unmix Drift: Component-Wise Drift Representation for Online Time Series Forecasting under Delayed Feedback

Unmix Drift以分解-比较-聚合构造部件级漂移表示，45个配置中44个MSE低于PROCEED且延迟相当。

[阅读原文](https://arxiv.org/abs/2611.37305)

## 内容

arXiv:2611.37305v1 Announce Type: cross
Abstract: Online time series forecasting (OTSF) needs to adapt to concept drift under delayed feedback, where complete labels for an $H$-step forecast become available only after $H$ time steps. Existing proactive methods such as PROCEED reduce this adaptation lag by comparing global representations of the current input and the latest historical reference. However, early aggregation may obscure component-level current-historical discrepancies and limit the resulting adaptation signal. To this end, we propose Unmix Drift, a proactive adaptation framework with component-wise drift construction. It follows a decompose-compare-aggregate strategy that preserves component-level discrepancies until final aggregation, combining normalized component-wise residuals with salience derived from pre-normalization response changes to form a compact drift representation for lightweight parameter modulation. Because component decomposition depends on the learned representation while parameter generation consumes the resulting drift signal, jointly training all modules from the outset exposes downstream modules to continuously changing intermediate representations. We therefore adopt a stage-wise warm-up strategy that sequentially refines the projection, decomposition, and generation modules in dependency order, providing more stable inputs to downstream stages. Experiments across three forecasting backbones, five real-world datasets, and three forecasting horizons show that Unmix Drift achieves lower MSE than PROCEED in 44 of 45 configurations and ranks first or second in all configurations on both MSE and MAE, while maintaining comparable per-step latency and GPU memory. The code is available at https://github.com/unmixd/unmix-drift.
