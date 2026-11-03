---
title: "FADE: A Flow-Based Approach for Multichannel Tail Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01849"
tags: ["FADE", "极值理论", "流模型"]
---

# FADE: A Flow-Based Approach for Multichannel Tail Estimation

提出FADE流式角度密度估计，在多接收机联合尾部建模中优于Logistic和MEL方法。

[阅读原文](https://arxiv.org/abs/2611.01849)

## 内容

arXiv:2611.01849v1 Announce Type: cross
Abstract: Ultra-Reliable Low-Latency Communication (URLLC) is vulnerable to rare low-received-power events, and the spatial-diversity benefits of multiple receivers can be significantly reduced when they experience simultaneous deep fading. Multivariate Extreme Value Theory (MEVT) provides a principled framework for characterizing such joint tail behavior. However, conventional MEVT methods often rely on restrictive parametric assumptions or discrete representations of the dependence structure, which may not fully capture complex multivariate tail behavior. This paper proposes Flow-based Angular Density Estimation (FADE), a flow-based approach for characterizing the dependence between extreme events across receivers within the MEVT framework. FADE transforms multivariate extremes into a standard extreme-value representation and uses a flow-based density estimator to learn the dependence structure from the transformed data without imposing a predefined parametric form. The proposed framework is evaluated using experimentally collected data from a UAV communication system, in which the UAV serves as the transmitter and communicates with two ground receivers. FADE provides closer agreement with the empirical joint CDF, achieving reductions of up to 22.4% in MAE compared with the state-of-the-art Logistic and Maximum Empirical Likelihood (MEL) methods, while also improving distributional agreement and reducing absolute bias.
