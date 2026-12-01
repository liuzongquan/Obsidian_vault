---
title: "MATCHA: Bridging the Gap between Sample and Wall-Clock Efficiency in Model-Based Multi-Agent Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40255"
tags: ["MATCHA", "多智能体RL", "端到端加速"]
---

# MATCHA: Bridging the Gap between Sample and Wall-Clock Efficiency in Model-Based Multi-Agent Reinforcement Learning

系统算法协同设计使基于模型的多智能体RL训练端到端加速最高16.3倍。

[阅读原文](https://arxiv.org/abs/2611.40255)

## 内容

arXiv:2611.40255v1 Announce Type: cross
Abstract: Model-based Multi-Agent Reinforcement Learning (MBMARL) has demonstrated superior sample efficiency compared to model-free baselines. However, its practical impact is often limited by high wall-clock training time. To bridge this gap, we introduce MATCHA, a system-algorithm co-design that makes search-based MBMARL efficient on modern accelerators. At system level, MATCHA implements an end-to-end, device-centric framework that keeps data collection, planning, and learning on the accelerator, massively reducing costly CPU-GPU communication. At the algorithmic level, we propose Path-Guided Frontier Search (PGFS), which selects nodes directly from the frontier of the tree using a global score based on cumulative path statistics. This reduces selection and expansion to a single vectorized tensor operation, avoiding depth-dependent sequential tree traversal on the GPU. Across SMAX, Overcooked, and MPE, MATCHA matches or exceeds the sample efficiency of strong MBMARL baselines while substantially reducing training time, achieving up to $\mathbf{16.3\times}$ end-to-end wall-clock speedup with minimal GPU resources.
