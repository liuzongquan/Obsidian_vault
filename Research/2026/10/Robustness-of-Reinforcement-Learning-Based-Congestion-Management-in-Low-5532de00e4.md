---
title: "Robustness of Reinforcement Learning-Based Congestion Management in Low-Voltage Grids"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.16004"
tags: ["强化学习", "配电网", "拥塞管理"]
---

# Robustness of Reinforcement Learning-Based Congestion Management in Low-Voltage Grids

提出随机森林预分类加actor-critic控制器的低压电网拥塞管理框架，准确参数下降低违规幅度98.9%。

[阅读原文](https://arxiv.org/abs/2607.16004)

## 内容

arXiv:2607.16004v2 Announce Type: replace-cross
Abstract: Increases in photovoltaic generation, charging of electric vehicles and heat-pump demand challenge operating limits in low-voltage distribution grids. This requires curative curtailment methods that can operate under sparse observability, noisy measurements, and imperfect grid models. Unlike prior end-to-end reinforcement-learning approaches for partially observable curtailment, this work decouples congestion detection and control by combining a random-forest violation pre-classifier with an actor-critic controller, and evaluates its robustness to measurement noise and grid-parameter mismatch. The framework is tested on a real low-voltage grid using synthetic future operating scenarios with low observability and controllability. With accurate grid parameters, the controller reduces total violation magnitude by 98.9%, and this performance remains nearly unchanged under the tested measurement-noise settings. Grid-model mismatch proves to be more challenging, but the controller still mitigates most violations under the tested mismatch assumptions.
