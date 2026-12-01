---
title: "MASA: Multi-Agent Asynchronous Structural Adaptation for Efficient Heterogeneous Agent Systems"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40631"
tags: ["MASA", "多智能体", "异步结构搜索"]
---

# MASA: Multi-Agent Asynchronous Structural Adaptation for Efficient Heterogeneous Agent Systems

提出MASA，用Stream-MCTS在线联合优化Agent拓扑与骨干路由，在复杂推理上降低端到端延迟。

[阅读原文](https://arxiv.org/abs/2611.40631)

## 内容

arXiv:2611.40631v1 Announce Type: new
Abstract: While Multi-Agent Systems (MAS) exhibit superior reasoning capabilities, their deployment is hindered by prohibitive inference latency and token costs. Existing optimization methods typically decouple topology generation from model routing and rely on a static "generate-then-optimize" paradigm, failing to address the dynamic trade-off between task structure and model heterogeneity. To address this, we propose MASA (Multi-agent Asynchronous Structural Adaptation), a training-free framework that performs online joint optimization of agent topology and backbone routing via a Stream-MCTS algorithm. MASA iteratively refines the task stream using graph rewriting operators, while employing an asynchronous pipelining mechanism to effectively mask the search overhead. This process is guided by a Max-Backup strategy, which balances throughput against agility to accurately navigate the combinatorial search space of heterogeneous agents. Empirical results on complex reasoning benchmarks demonstrate that MASA achieves a superior Pareto frontier, significantly reducing end-to-end latency compared to static and decoupled baselines.
