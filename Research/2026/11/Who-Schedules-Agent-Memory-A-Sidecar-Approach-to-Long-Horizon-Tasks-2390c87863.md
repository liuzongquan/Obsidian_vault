---
title: "Who Schedules Agent Memory? A Sidecar Approach to Long-Horizon Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00779"
tags: ["MemSidecar", "记忆调度", "长程任务"]
---

# Who Schedules Agent Memory? A Sidecar Approach to Long-Horizon Tasks

提出MemSidecar将记忆调度与任务执行解耦，两种模式在MCP-Persona上达41.23%与44.34%。

[阅读原文](https://arxiv.org/abs/2611.00779)

## 内容

arXiv:2611.00779v1 Announce Type: new
Abstract: As large language model agents increasingly undertake complex, long-horizon tasks, memory has become an important component for supporting sustained decision-making and action. Existing methods primarily focus on memory storage, updating, and retrieval, but often overlook how memory scheduling affects task execution: the main agent must identify memory needs, initiate retrieval, and wait for results while advancing the task, increasing both scheduling burden and execution time. To address this problem, we propose MemSidecar, which decouples memory scheduling from task execution through two independently selectable modes. Hooks directly delivers bound memory to the main agent when execution events match predefined conditions. Foresight uses an independent agent to predict potential queries, retrieve results in parallel, and store them in a cache, delivering matching and valid results when actual requests arrive. Hooks and Foresight achieve scores of 41.23% and 44.34% on MCP-Persona, respectively, while effectively reducing execution costs and latency and improving the efficiency of long-horizon agent execution.
