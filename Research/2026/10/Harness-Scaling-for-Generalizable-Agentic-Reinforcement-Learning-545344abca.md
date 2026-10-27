---
title: "Harness Scaling for Generalizable Agentic Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29458"
tags: ["Harness Scaling", "Agentic RL", "跨harness泛化"]
---

# Harness Scaling for Generalizable Agentic Reinforcement Learning

将harness多样性作为agentic RL的独立扩展维度，构建因子化harness空间并均衡采样训练，在多基准上提升对未见harness组合与外部黑盒harness的泛化。

[阅读原文](https://arxiv.org/abs/2610.29458)

## 内容

arXiv:2610.29458v2 Announce Type: replace-cross
Abstract: Agent harnesses have become a central component of modern agentic systems, shaping how models use tools, manage context, and coordinate long-horizon interaction. Realizing the benefits of these harnesses depends on how effectively the underlying model can make use of them, motivating reinforcement learning directly through the harness. While recent efforts have explored harness diversification to reduce specialization to particular execution settings, how to systematically construct and organize harness diversity for cross-harness generalization remains insufficiently understood. This work studies Harness Scaling as a distinct scaling dimension for agentic RL, focusing on structured variation in how policies execute and interact with the same underlying task and environment. Concretely, we construct a factorized harness space, select a compact training subset with balanced factorial coverage, and organize cross-harness training through locality-aware task assignment. Across multiple benchmarks, model scales, and RL algorithms, Harness Scaling consistently improves generalization to unseen harness combinations. Moreover, policies trained through structured white-box harness variation transfer effectively to unseen external black-box harnesses, outperforming policies trained through a single complex black-box harness. These results establish harness diversity as a meaningful scaling dimension for agentic RL and highlight the importance of how this diversity is organized for cross-harness generalization.
