---
title: "HTN-Orchestrate: A Hierarchical Task Network Framework for Multi-Agent Orchestration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22195"
tags: ["HTN-Orchestrate", "多智能体", "任务网络"]
---

# HTN-Orchestrate: A Hierarchical Task Network Framework for Multi-Agent Orchestration

提出HTN-Orchestrate两层框架，用层次任务网络协调多智能体，BrowseComp达89.73%。

[阅读原文](https://arxiv.org/abs/2610.22195)

## 内容

arXiv:2610.22195v2 Announce Type: replace
Abstract: Orchestrating multiple agents on a complex task requires reconciling local subtask execution with global task planning. Dynamic dispatch approaches provide execution flexibility but do not explicitly model subtask hierarchies or dependencies, while predefined workflows impose this structure but fix the decomposition before execution begins. Therefore, we introduce HTN-Orchestrate, a two-layer framework that separates these responsibilities through a hierarchical task network (HTN). The Planner maintains subtask hierarchies and dependencies, deferring decomposition until prerequisite results become available, while local Orchestrators schedule workers to execute each leaf subtask. Results propagate upward under \textbf{AND} semantics, and accumulated findings inform a rebuilt task network when the current decomposition cannot resolve the task. On five benchmarks spanning web research, scientific reasoning, and research workflows, HTN-Orchestrate outperforms ReAct, Agent Team, and DeepSeek Harness using the same base model, achieving 89.73% accuracy on BrowseComp and 73.44% on SUPERChem, exceeding Agent Team by 2.45 and 4.69 percentage points, respectively.
