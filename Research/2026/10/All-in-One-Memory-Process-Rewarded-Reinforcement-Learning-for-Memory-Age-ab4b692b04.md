---
title: "All-in-One Memory: Process-Rewarded Reinforcement Learning for Memory Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21147"
tags: ["AiO-Mem", "记忆Agent", "过程奖励"]
---

# All-in-One Memory: Process-Rewarded Reinforcement Learning for Memory Agents

提出All-in-One Memory统一记忆检索与写入奖励空间，用过程奖励与PA-DAPO优化策略，提升长上下文记忆基准准确率。

[阅读原文](https://arxiv.org/abs/2610.21147)

## 内容

arXiv:2610.21147v1 Announce Type: new
Abstract: Large language models increasingly rely on external memory to answer queries grounded in long-horizon histories such as multi-session dialogues and lengthy documents. However, existing memory methods often optimize retrieval and memory construction separately, without a shared reward space for evaluating search, writing, and stopping decisions. To address this, we propose All-in-One Memory (AiO-Mem), which organizes these operations as transitions over a shared evidence state and directly evaluates the semantic quality of each action in a unified reward space. AiO-Mem compiles heterogeneous histories into source-traceable multi-view events, providing a shared substrate for retrieval and memory writing. A unified memory policy actor then rolls out complete interaction trajectories over this shared evidence state. A separate trajectory-conditioned process reward model is trained through evidence-grounded supervised fine-tuning and trajectory-level DPO to assign process scores to the collected trajectories. These scores are aggregated into an action-balanced trajectory reward and used by Process-Aligned DAPO (PA-DAPO) to optimize the memory policy. Across long-context memory benchmarks, AiO-Mem consistently improves answer accuracy over both static memory systems and RL-trained memory agents.
