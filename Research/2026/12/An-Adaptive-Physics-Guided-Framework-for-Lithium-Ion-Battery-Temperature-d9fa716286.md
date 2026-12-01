---
title: "An Adaptive Physics-Guided Framework for Lithium-Ion Battery Temperature Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41213"
tags: ["电池温度预测", "物理引导", "iTransformer"]
---

# An Adaptive Physics-Guided Framework for Lithium-Ion Battery Temperature Forecasting

提出物理引导自适应电池温度预测框架，结合ECM/EKF与iTransformer-GRU降低多horizon误差。

[阅读原文](https://arxiv.org/abs/2611.41213)

## 内容

arXiv:2611.41213v1 Announce Type: new
Abstract: Accurate forecasting of lithium-ion battery temperature is essential for proactive thermal management and safe battery operation. However, existing approaches may inadequately capture historical operating information, inter-variable dependencies, and variations across battery cells. This study proposes an adaptive physics-guided framework for battery surface temperature forecasting. A second-order equivalent circuit model (ECM) with hysteresis and an extended Kalman filter (EKF) estimates the state of charge, polarisation voltages, and hysteresis state. These physically interpretable states complement measured current, voltage, and temperature with historical electrical information. An inverted Transformer (iTransformer) and a gated recurrent unit (GRU) jointly capture inter-variable dependencies and temporal dynamics. Low-rank adaptation (LoRA) enables parameter-efficient online adaptation using only previously observed temperature targets. The framework is evaluated on two experimental datasets comprising LCO and NMC batteries under diverse loading profiles and ambient temperatures from 5 to 45 degrees Celsius. At prediction horizons of 10, 100, and 300 s, the adaptive framework achieves root mean squared errors of 0.0491, 0.1703, and 0.5867 degrees Celsius on the LCO dataset and 0.0065, 0.1037, and 0.2556 degrees Celsius on the NMC dataset, respectively. It significantly outperforms all evaluated learned baselines at all three horizons on the LCO dataset and at the 10 s horizon on the NMC dataset. These findings demonstrate the potential of integrating physics-guided state representation, channel-temporal learning, and online adaptation for battery temperature forecasting.
