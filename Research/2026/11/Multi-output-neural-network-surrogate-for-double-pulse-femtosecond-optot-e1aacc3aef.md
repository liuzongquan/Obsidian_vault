---
title: "Multi-output neural network surrogate for double-pulse femtosecond optothermal control of thin silicon films on fused silica"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20301"
tags: ["飞秒激光", "神经网络代理", "薄膜"]
---

# Multi-output neural network surrogate for double-pulse femtosecond optothermal control of thin silicon films on fused silica

用多输出前馈网络代理双脉冲飞秒激光薄膜光热模型，6个耦合观测量R²均超0.9998。

[阅读原文](https://arxiv.org/abs/2611.20301)

## 内容

arXiv:2611.20301v1 Announce Type: cross
Abstract: We introduce a multi-output feedforward neural network surrogate trained on a coupled multiple-reflection and two-temperature model to map double-pulse femtosecond laser excitation (1030 nm) of crystalline silicon films on fused silica across film thicknesses (50-500 nm) and inter-pulse delays (0-10ps). Trained via Levenberg-Marquardt optimization on 2000 physical simulations, the dual-hidden-layer network ([40,30] neurons) simultaneously predicts six strongly coupled optothermal observables, peak electron temperature, peak lattice temperature, peak carrier density, minimum and maximum absorptivity and minimum refractive index achieving coefficients of determination R2 larger than 0.9998 across all targets. Evaluating a dense 200 by 200 design grid in milliseconds resolves pronounced thin-film interference fringes and carrier-induced index modulation, identifying an optimal optothermal coupling regime at d=156 nm and Dt=4.572 ps. This unified machine-learning workflow eliminates computationally expensive multi-physics runtime bottlenecks for real-time laser processing control and inverse photonic thin-film design.
