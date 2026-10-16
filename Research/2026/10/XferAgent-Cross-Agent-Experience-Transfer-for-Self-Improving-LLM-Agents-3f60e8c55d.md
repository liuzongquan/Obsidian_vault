---
title: "XferAgent: Cross-Agent Experience Transfer for Self-Improving LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19581"
tags: ["XferAgent", "跨智能体迁移", "经验图"]
---

# XferAgent: Cross-Agent Experience Transfer for Self-Improving LLM Agents

提出XferAgent用本地与共享经验图实现异构LLM智能体间的经验迁移。

[阅读原文](https://arxiv.org/abs/2610.19581)

## 内容

arXiv:2610.19581v1 Announce Type: cross
Abstract: Large language model (LLM) agents can reuse experience from prior task executions to improve performance on subsequent tasks. Although existing methods enable cross-agent experience sharing, differences in agents' execution histories and task requirements make shared experiences difficult to reuse effectively. We propose XferAgent, a framework for cross-agent experience transfer that organizes reusable experience in local and shared experience graphs. XferAgent reconciles compatible contributions from heterogeneous agents while avoiding unreliable merges. For each new task, it selects shared experiences and integrates them with the target agent's local experience to support task execution. Experiments across diverse task domains show improvements over representative memory-based methods and effective experience transfer between heterogeneous agent frameworks. Cumulative task success also increases over successive task passes as agents update and reuse their experiences.
