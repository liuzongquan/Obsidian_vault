---
title: "LongHorizon-Harness: Advancing Long-Horizon Agents for Real-World Tasks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.01964"
tags: ["长程Agent", "任务状态管理", "OSWorld"]
---

# LongHorizon-Harness: Advancing Long-Horizon Agents for Real-World Tasks

提出外部化任务状态与审计循环的长程Agent框架，Qwen3.7-Plus在WeaveBench从51.8%升至80.7%。

[阅读原文](https://arxiv.org/abs/2608.01964)

## 内容

arXiv:2608.01964v2 Announce Type: replace
Abstract: Large language model (LLM) agents increasingly undertake long-horizon tasks that require sustained reasoning, tool use, and revision across many interdependent steps. However, existing agent harnesses maintain task execution, task state, and completion assessment within a growing context, making the state difficult to track and allowing incorrect self-assessments to propagate into later decisions. We reformulate long-horizon execution as a task-state management problem and propose LongHorizon-Harness, which maintains the task state explicitly outside execution and updates it only with facts independently verified from the environment. Its Manage-Execute-Audit(MEA) loop uses a manager to maintain the task state and determine the next subtask, a fresh-context executor to perform it, and a read-only auditor to verify the resulting environment state before the next round. A lightweight AgentAdapter supports interchangeable model and harness backends without modifying their native agent loops. LongHorizon-Harness improves Qwen~3.7-Plus from 51.8% to 80.7% on WeaveBench, from 69.7% to 77.2% on Terminal-Bench~2.1, and from 2.8% to 8.3% on OSWorld~2.0. It also raises Claude Opus~4.7 from 20.0% to 34.3% on an OSWorld2.0 subset, demonstrating consistent gains across models, harnesses, and interaction domains.
