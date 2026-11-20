---
title: "FlexTSF: A Flexible Forecasting Model for Time Series with Variable Regularities"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2410.23160"
tags: ["FlexTSF", "不规则时序", "IVP Patcher"]
---

# FlexTSF: A Flexible Forecasting Model for Time Series with Variable Regularities

提出处理不规则采样的时序预测模型，用初值问题分块模块统一处理缺失与变长。

[阅读原文](https://arxiv.org/abs/2410.23160)

## 内容

arXiv:2410.23160v3 Announce Type: replace-cross
Abstract: Generalizing across time series with irregular temporal structures poses a persistent challenge for universal time series forecasting models. Existing approaches often assume regular sampling or depend heavily on imputation, which limits their applicability in real-world scenarios where irregularities are prevalent due to diverse sensing devices and recording practices. To address this gap, we propose FlexTSF, a flexible and domain-adaptive forecasting model specifically designed for time series with variable temporal regularities. At its foundation lies the IVP Patcher, a continuous-time patching module leveraging Initial Value Problems (IVPs) to inherently handle uneven sampling intervals, variable sequence lengths, and missing values. Built upon a decoder-only Transformer architecture, FlexTSF integrates normalized timestamp inputs and domain-specific statistical descriptors through a specialized causal self-attention mechanism, enabling adaptability across domains. Extensive experiments on 16 datasets demonstrate FlexTSF's effectiveness, significantly outperforming existing models in classic forecasting scenarios, zero-shot generalization, and low-resource fine-tuning conditions.
