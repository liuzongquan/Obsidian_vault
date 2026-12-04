---
title: "Localized Hebbian Learning Stability of Large-Scale On-line Active Learning Systems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05101"
tags: ["在线学习", "李雅普诺夫", "预测编码"]
---

# Localized Hebbian Learning Stability of Large-Scale On-line Active Learning Systems

为逐层局部误差校正的在线主动学习系统建立局部稳定性理论，稳定性证书与网络深度和参数量无关。

[阅读原文](https://arxiv.org/abs/2612.05101)

## 内容

arXiv:2612.05101v1 Announce Type: new
Abstract: Localising prediction error transforms the stability analysis of deep online learning from a globally coupled problem into one defined at the level of individual layers. This matters for deployed systems such as autonomous vehicles and robots, where sensory conditions change continuously and labelled targets are unavailable at run time. In conventional adaptation driven by error signals, an output residual must travel through many nonlinear layers before internal parameters can be updated, making convergence difficult to certify. This paper develops a local stability theory for online active learning systems in which each layer is corrected by its own mismatch. The local mismatch decouples the hierarchy, assigns each layer a Lyapunov energy that cannot increase, and extends stability from one representative layer to the entire system. A network based on predictive coding provides a concrete realisation: states in higher layers generate descending predictions for lower layers, where local errors are evaluated against ascending feedforward estimates. Through variational free energy minimisation, the same construction separates rapid representation inference from slower parameter learning and links prior protection to the Fisher metric. With strictly monotonic activations in hidden layers and sensing that evolves continuously in time, the resulting stability certificate remains independent of network depth and parameter count.
