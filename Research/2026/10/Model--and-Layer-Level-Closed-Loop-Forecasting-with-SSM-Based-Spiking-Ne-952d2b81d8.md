---
title: "Model- and Layer-Level Closed-Loop Forecasting with SSM-Based Spiking Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28495"
tags: ["脉冲神经网络", "状态空间模型", "时间序列预测"]
---

# Model- and Layer-Level Closed-Loop Forecasting with SSM-Based Spiking Neural Networks

探索脉冲神经网络在时间序列预测中的闭环策略，比较模型级与层级闭环反馈在ETT-small上的表现，结果显示两种方法与S4零掩码相当或更优，多数情形追平SpaceTime。

[阅读原文](https://arxiv.org/abs/2610.28495)

## 内容

arXiv:2610.28495v1 Announce Type: cross
Abstract: Deep State-Space Models (Deep SSMs) have shown promising performance and computational benefits in processing of time-series data with complex temporal dependencies. Spiking neural networks (SNNs) constitute a biologically inspired class of deep SSMs, where computing blocks communicate through spikes, discrete single-bit events rather than continuous activation functions. A particularly important task in time-series processing is forecasting, i.e. predicting future values of a sequence from past observations alone. However, how to best perform forecasting with SNNs is an open question, where the standard autoregressive nature of the data processing with SNNs requires values that are not available during the forecasting phase. In this article, we address this challenge. We explore two closed-loop forecasting strategies, in which the network's own generated values are fed back into the network as if they were observed past values: (i) model-level and (ii) layer-level closed-loop forecasting. We evaluate these approaches on the ETT-small datasets, a standard benchmark for time-series forecasting, under both spike-based and continuous activation functions. We compare the proposed closed-loop approaches against state-of-the-art methods such as SpaceTime, as well as the zero-masking baseline in S4. Both of the proposed approaches perform comparably to or better than zero-masking with S4, and in most cases match SpaceTime. These findings highlight the trade-off between continuous and low-bit quantized activations, and demonstrate that the proposed Deep SSM architectures provide a competitive framework for forecasting.
