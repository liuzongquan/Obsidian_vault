---
title: "ActiveMem: Dynamic Latent Memory Trees for Long-Horizon Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.33244"
tags: ["ActiveMem", "记忆树", "长程智能体"]
---

# ActiveMem: Dynamic Latent Memory Trees for Long-Horizon Agents

提出ActiveMem将智能体经验组织为依赖感知的潜在执行树，并用强化学习学习扩展、检索与剪枝策略，提升任务完成与记忆效率。

[阅读原文](https://arxiv.org/abs/2609.33244)

## 内容

arXiv:2609.33244v2 Announce Type: replace
Abstract: Large Language Model (LLM) agents increasingly rely on external memory to support long-horizon reasoning and decision making. Existing memory systems typically retrieve historical trajectories or summaries as independent context fragments, overlooking the procedural dependencies underlying multi-step execution. As memory scales, such flat retrieval introduces context fragmentation and cross-task interference, leading to structurally inconsistent reasoning trajectories. We propose ActiveMem, a hierarchical memory framework that recursively organizes agent experiences into dependency-aware latent execution trees. ActiveMem abstracts trajectories into reusable subtask nodes while explicitly preserving execution transitions, enabling coherent reasoning-path retrieval conditioned on the current execution state. To support continual adaptation, ActiveMem further learns dynamic memory expansion, retrieval, and pruning policies through reinforcement learning. Experiments across various agent benchmarks demonstrate that ActiveMem consistently improves task completion, reasoning stability, and memory efficiency over existing memory-based agents. Moreover, ActiveMem enables compact open-weight models to achieve competitive performance with substantially larger proprietary systems.
