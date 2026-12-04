---
title: "GEAR: Bridging the Planner-Actor Gap via Gradient-Aligned Policy Extraction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04799"
tags: ["GEAR", "模型强化学习", "HumanoidBench"]
---

# GEAR: Bridging the Planner-Actor Gap via Gradient-Aligned Policy Extraction

提出GEAR梯度对齐正则，从HJB方程导出几何对齐度量，缓解规划器与执行器错配，在HumanoidBench上样本效率领先。

[阅读原文](https://arxiv.org/abs/2612.04799)

## 内容

arXiv:2612.04799v1 Announce Type: cross
Abstract: Hybrid model-based reinforcement learning (MBRL) integrates lookahead planning with actor-critic optimization for exceptional sample efficiency. However, this decoupled architecture suffers from a critical planner-actor mismatch. Existing policy alignment methods face a structural dilemma: forward KL triggers mode-covering objective conflicts, while reverse KL relies on brittle proxies that bottleneck expressivity. To address this challenge, we propose Gradient-Embedded Alignment Regularization (GEAR), a unified in-sample extraction framework. At its core, we derive a first-order geometric alignment metric from the continuous-time Hamilton-Jacobi-Bellman (HJB) equation to evaluate action evolution against the local value gradient. By embedding this metric as an absolute modulation weight, GEAR eliminates spurious imitation and transforms the inherently diffuse forward KL into a focused, mode-seeking objective. Evaluations on the challenging HumanoidBench suite demonstrate GEAR achieves significantly higher sample efficiency and asymptotic performance than state-of-the-art baselines. The project code is available at https://github.com/Arya87/GEAR.
