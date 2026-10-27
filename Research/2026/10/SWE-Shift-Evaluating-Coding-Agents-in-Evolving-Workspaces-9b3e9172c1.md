---
title: "SWE-Shift: Evaluating Coding Agents in Evolving Workspaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32196"
tags: ["SWE-Shift", "编码 Agent", "GPT-6 Astra"]
---

# SWE-Shift: Evaluating Coding Agents in Evolving Workspaces

论文提出 SWE-Shift 基准，在任务执行中途引入工作区变更评估编码 Agent，17 个系统中 GPT-6 Astra 成功率从 67.35% 降至 24.79%。

[阅读原文](https://arxiv.org/abs/2610.32196)

## 内容

arXiv:2610.32196v1 Announce Type: new
Abstract: Repository-level coding benchmarks largely assume that tasks and environments remain unchanged throughout execution. In software development, code, dependencies, runtime state, and requirements can change while an agent is still working. We introduce SWE-Shift, a benchmark for evaluating coding agents under such mid-execution changes. From the same saved history and workspace, a Clean continuation proceeds without intervention, while a matched Shifted continuation receives a task-relevant update. Success requires completing the current task, preserving still-valid work, and satisfying the applicable state and evidence checks. The benchmark contains 120 scenarios across 12 change families, each evaluated at nine scheduled intervention positions. We evaluate 17 coding-agent systems, all of which have lower Shifted than Clean success. GPT-6 Astra drops from 67.35% to 24.79%, with 20.34% paired success. Tool/session changes and stale evidence yield zero paired success across all systems. Late-position paired success is lower for some systems and higher for others. These results show that success on the unchanged task can coexist with failures to preserve work, recover state, or refresh evidence after an update.
