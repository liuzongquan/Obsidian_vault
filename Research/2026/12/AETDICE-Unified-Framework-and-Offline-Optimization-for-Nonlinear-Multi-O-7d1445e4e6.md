---
title: "AETDICE: Unified Framework and Offline Optimization for Nonlinear Multi-Objective RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.31178"
tags: ["AETDICE", "多目标RL", "离线优化"]
---

# AETDICE: Unified Framework and Offline Optimization for Nonlinear Multi-Objective RL

提出AET框架统一非线性多目标RL的SER与ESR，并给出离线算法AETDICE。

[阅读原文](https://arxiv.org/abs/2606.31178)

## 内容

arXiv:2606.31178v2 Announce Type: replace-cross
Abstract: Optimizing nonlinear preferences in multi-objective reinforcement learning (MORL) captures complex trade-offs such as fairness or efficiency. However, the order of scalarization and expectation divides nonlinear MORL objectives into two distinct paradigms: Scalarized Expected Return (SER) and Expected Scalarized Return (ESR). SER requires global-level optimization and ESR requires non-Markovian policies, and the two have been addressed by separate optimization strategies. We unify them through the Aggregation-Expectation-Transformation (AET) framework. Through a tripartite decomposition of scalarization, AET recovers SER and ESR as special cases and also admits objectives that combine both levels of nonlinearity. Building on this framework, we propose AETDICE, a tractable offline RL algorithm for AET objectives. AETDICE absorbs the trajectory-level nonlinearity into a transformed per-step reward on an augmented state space and applies finite-horizon DICE-style density-ratio estimation, enabling sample-based optimization from static datasets. AETDICE addresses both requirements within a single method and captures the distinct trade-offs induced by AET objectives, including those that combine both levels of nonlinearity, which existing approaches do not address.
