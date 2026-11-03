---
title: "Spectral and Conformal: Neural Network Methods for Calibrated Trajectory Prediction and Control-Point Intervals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00231"
tags: ["轨迹预测", "共形预测", "谱骨干网络"]
---

# Spectral and Conformal: Neural Network Methods for Calibrated Trajectory Prediction and Control-Point Intervals

提出谱骨干网络与改进共形分位数回归框架，实现校准的轨迹级覆盖和控制点区间，四旋翼推理耗时3.45ms。

[阅读原文](https://arxiv.org/abs/2611.00231)

## 内容

arXiv:2611.00231v1 Announce Type: cross
Abstract: Autonomous systems that navigate their environment need methods to quickly assess the feasibility and safety of desired trajectories. Traditional solutions that rely on numerical integration can be computationally heavy, while fast data-driven surrogates lack the formal guarantees that numerical approaches provide. This work demonstrates a framework that uses (1) a neural network with a spectral backbone to learn trajectories and quantile bands with built-in constraints (initial conditions and stability); (2) a modified conformal quantile regression to provide calibrated, joint trajectory-level coverage; and (3) interval arithmetic to extend noise-free coverage guarantees to control points. After refactoring the network for inference, the trajectory inference time for a quadrotor under a closed-loop linear quadratic regulator is 3.45~ms on a Raspberry Pi Zero 2 W. The total pipeline time, including trajectory inference time, is 9.81~ms, or approximately 100~Hz, consistent with typical control rates.
