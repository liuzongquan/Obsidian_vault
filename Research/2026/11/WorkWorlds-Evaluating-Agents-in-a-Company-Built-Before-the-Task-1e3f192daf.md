---
title: "WorkWorlds: Evaluating Agents in a Company Built Before the Task"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.23806"
tags: ["WorkWorlds", "Agent评测", "环境构建"]
---

# WorkWorlds: Evaluating Agents in a Company Built Before the Task

提出WorkWorlds，基于真实药企数据重建公司环境，192次评测中Agent证据获取率由90.4%降至72.8%。

[阅读原文](https://arxiv.org/abs/2609.23806)

## 内容

arXiv:2609.23806v3 Announce Type: replace
Abstract: Many knowledge work benchmarks are built around single tasks, where the context and files for each task are selected concurrently or after task definition. Research has argued that this construction method does not reflect real workplace work, yet the impact has never been measured under controlled conditions. To compare the two constructions under controlled conditions, we introduce WorkWorlds, an infrastructure that modularizes company components into revision, date, and employee seat to be separately adjusted. Using historical data donated by a real company, we reconstructed a pharmaceutical company, PharmaCo. Two experts with over ten years of industry experience each wrote eight tasks based on real events that occurred at the company, and each independently constructed a task-specific environment for every task. Across 192 controlled evaluations, when the agent was switched from the task-specific environment to all the materials truly visible to the employee, evidence access dropped from 90.4 percent to 72.8 percent, and the criterion pass rate dropped from 76.7 percent to 68.0 percent. However, in cases where the agent found the required evidence, the pass rates under both conditions were almost identical. Furthermore, switching between the environments built by the two experts for the same task resulted in an average pass rate difference of 6.6 percentage points. The three agents also gained by different amounts, which changed the gaps between them. We argue that benchmarks should report how environment materials were selected and, if possible, they should test agent score changes after changing the environment builder.
