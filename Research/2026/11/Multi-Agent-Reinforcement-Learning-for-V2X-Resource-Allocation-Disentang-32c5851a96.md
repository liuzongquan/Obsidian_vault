---
title: "Multi-Agent Reinforcement Learning for V2X Resource Allocation: Disentangling MARL Challenges Through Benchmarking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.06607"
tags: ["MARL", "V2X资源分配", "基准测试"]
---

# Multi-Agent Reinforcement Learning for V2X Resource Allocation: Disentangling MARL Challenges Through Benchmarking

构建C-V2X资源分配MARL基准，逐步解耦非平稳、协调与泛化挑战并评估八种算法。

[阅读原文](https://arxiv.org/abs/2603.06607)

## 内容

arXiv:2603.06607v3 Announce Type: replace-cross
Abstract: Multi-agent reinforcement learning (MARL) has emerged as a promising approach to radio resource allocation (RRA) in cellular vehicle-to-everything networks. However, MARL challenges such as non-stationarity, coordination difficulty, large joint action spaces, partial observability, and limited robustness and generalization are often intertwined, making it difficult to identify the key performance bottlenecks and determine which MARL paradigms address them effectively. We introduce a challenge-disentangling benchmarking framework that formulates C-V2X RRA as a hierarchy of multi-agent interference games and constructs learning tasks that progressively introduce MARL challenges, enabling their incremental performance effects to be quantified. Using topology datasets generated with the Simulation of Urban MObility (SUMO) simulator, we systematically evaluate eight representative MARL algorithms spanning value-based and actor-critic methods under Independent Learning and Centralized Training with Decentralized Execution. Three main insights emerge. First, robustness across diverse vehicular topologies is a major performance bottleneck at larger network scales, reducing the average normalized return by up to 35 percentage points in the 16-agent setting. Second, actor-critic methods increasingly outperform value-based methods at larger network scales, particularly in more complex tasks, with an average performance advantage of up to 36.3 percentage points. Third, Independent Proximal Policy Optimization provides a strong and scalable baseline, achieving performance close to its CTDE counterpart while avoiding the scalability burden of centralized training. These findings identify future research directions for MARL-based C-V2X RRA, while the systematic evaluation framework and publicly available code and datasets provide a reproducible foundation for developing and evaluating new algorithms.
