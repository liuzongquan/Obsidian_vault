---
title: "AutoPersona: Continuous Personalization Injection for Long-Horizon Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36908"
tags: ["AutoPersona", "个性化注入", "长程任务"]
---

# AutoPersona: Continuous Personalization Injection for Long-Horizon Tasks

提出AutoPersona，用工作区与人格双记忆并由独立PersonaAgent在每个子任务前注入个性化条件，异步协作降低延迟，三个基准提升准确率与速度。

[阅读原文](https://arxiv.org/abs/2611.36908)

## 内容

arXiv:2611.36908v1 Announce Type: new
Abstract: Personal assistant agents increasingly perform long-horizon tasks that require planning and tool use across multiple stages. Personalization is essential for understanding user needs and providing continued assistance. Existing memory systems primarily support the storage, retrieval, and updating of historical information. However, supplying historical context alone does not ensure that relevant preferences remain effective throughout a task chain, while processing memory sequentially before each subtask adds latency. We introduce AutoPersona, a continuous personalization injection framework for long-horizon tasks. AutoPersona organizes task state and user preferences into Workspace Memory and Persona Memory, and separates personalized memory use from general task execution. A main agent plans and executes an ordered task chain, while a dedicated PersonaAgent retrieves relevant memories and converts them into personalized conditions and guidance injected before each subtask. Supervised fine-tuning and reinforcement learning train PersonaAgent to select and summarize task-relevant information. An asynchronous collaboration mechanism prepares guidance for subsequent subtasks while the main agent executes the current one, overlapping memory processing with task execution. Experiments on VitaBench 2.0, Pi-Bench, and Persona2Web show improvements in personalized task accuracy and execution speed.
