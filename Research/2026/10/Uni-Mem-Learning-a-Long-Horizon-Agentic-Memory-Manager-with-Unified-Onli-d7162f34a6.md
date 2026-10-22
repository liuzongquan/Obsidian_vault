---
title: "Uni-Mem: Learning a Long-Horizon Agentic Memory Manager with Unified Online Policy Optimization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29671"
tags: ["Uni-Mem", "智能体记忆", "GRPO"]
---

# Uni-Mem: Learning a Long-Horizon Agentic Memory Manager with Unified Online Policy Optimization

提出Uni-Mem用阶段解耦GRPO和事件级信用分配，联合学习智能体记忆构建与检索。

[阅读原文](https://arxiv.org/abs/2610.29671)

## 内容

arXiv:2610.29671v1 Announce Type: new
Abstract: Long-term agent memory is shifting from predefined workflows toward learnable policies for memory construction and retrieval. Existing learning-based methods either optimize construction alone or combine retrieval-side online reinforcement learning (RL) with offline construction supervision, limiting co-adaptation between the two stages. In this paper, we explore end-to-end online RL for a unified memory manager (Uni-Mem) that learns both capabilities under a shared policy. However, joint optimization with existing RL algorithms such as GRPO faces confounded group comparisons and sparse feedback over long memory-management trajectories. To this end, we propose Stage-Decoupled GRPO, which alternates construction and retrieval optimization while controlling variation from the other stage within each rollout group, yielding stage-specific learning signals. We further introduce Event-Wise Credit Assignment (ECA), which localizes feedback to responsible events and propagates event-level advantages to their constituent operations. Experiments on LoCoMo and LongMemEval show that Uni-Mem outperforms the strongest RL-based memory, demonstrating the effectiveness of jointly learning memory construction and retrieval via Stage-Decoupled GRPO and ECA.
