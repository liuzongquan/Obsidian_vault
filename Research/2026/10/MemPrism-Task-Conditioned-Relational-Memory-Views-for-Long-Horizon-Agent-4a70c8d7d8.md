---
title: "MemPrism: Task-Conditioned Relational Memory Views for Long-Horizon Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.06745"
tags: ["MemPrism", "关系记忆视图", "长程Agent"]
---

# MemPrism: Task-Conditioned Relational Memory Views for Long-Horizon Agents

提出任务条件化关系记忆框架，按当前任务动态构建工作记忆视图并降低记忆token消耗。

[阅读原文](https://arxiv.org/abs/2608.06745)

## 内容

arXiv:2608.06745v2 Announce Type: replace
Abstract: Long-horizon agents performing multi-step Web tasks must reuse earlier page observations and interactions to support subsequent actions. However, preserving relevant history does not ensure that it exposes the relations needed for the current decision. We call this gap representation mismatch. To this end, we propose MemPrism, a task-conditioned relational memory framework that separates persistent experience storage from decision-time working memory. MemPrism records interactions as the event stream and dynamically constructs relational views according to the current task context. A lightweight view policy selects the relation structure, evidence range, outcome condition, and granularity, while a deterministic composer and renderer transform historical facts into a temporary optical working-memory view for a frozen task policy. Experiments on long-horizon embodied and web-agent benchmarks show that MemPrism consistently improves the task performance, especially as trajectories become longer, while reducing memory token consumption. Furthermore, the learned view policy transfers across different VLMs without additional adaptation, demonstrating the effectiveness of task-conditioned relational views as a general memory interface for agents.
