---
title: "Dynamic Task Allocation with Dialogue"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23119"
tags: ["任务分配", "多智能体", "对话"]
---

# Dynamic Task Allocation with Dialogue

提出通信增强的贝叶斯任务分配框架，在部分可观测Overcooked中平均快18个时间步完成任务。

[阅读原文](https://arxiv.org/abs/2611.23119)

## 内容

arXiv:2611.23119v1 Announce Type: new
Abstract: Effective multi-agent collaboration requires agents to adapt task allocation as goals and responsibilities evolve. Prior task-allocation frameworks often assume static goals, full observability, or rely on large language models (LLMs) without explicit, verifiable beliefs about task allocation or intent. These assumptions limit their applicability to real-world collaboration, where agents often lack full information about each other's actions, progress, or local environment. To support dynamic task allocation under partial observability, we introduce a communication-augmented Bayesian task-allocation framework. Our agent uses dialogue to reduce uncertainty about the environment and collaborators, while keeping decisions grounded in explicit probabilistic beliefs. We evaluate our framework in an Overcooked domain extended with dynamically arriving tasks under both full and partial object-space observability. Our communication agent consistently outperforms a vanilla LLM agent in both settings. Additionally, our framework performs comparably to a non-communicating task-allocation baseline under full observability, but substantially outperforms it under partial observability as task complexity increases by an average speed up of 0.585 and completes on average 18 timesteps faster. These results indicate that our agent is more efficient in dynamic task allocation than baselines in partially observable environments, and that communication is important as available information decreases.
