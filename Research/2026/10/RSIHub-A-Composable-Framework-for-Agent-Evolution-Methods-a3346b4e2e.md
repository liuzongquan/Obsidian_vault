---
title: "RSIHub: A Composable Framework for Agent-Evolution Methods"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32253"
tags: ["RSIHub", "Agent进化", "开源框架"]
---

# RSIHub: A Composable Framework for Agent-Evolution Methods

论文开源 RSIHub 框架，用可组合算子与 recipe 统一 Agent 进化方法的构建、对比与扩展，最大 pass@1 提升 13.5 个百分点。

[阅读原文](https://arxiv.org/abs/2610.32253)

## 内容

arXiv:2610.32253v1 Announce Type: new
Abstract: Agent-evolution methods use execution feedback to improve prompts, skills, tools, and orchestration, but their implementations often rebuild the same experimental machinery. We present RSIHub, an open-source framework for building, comparing, and extending these methods on shared infrastructure. Recipes compose reusable operators and declare mutable resources; RSIHub supplies execution, evaluation, recovery, and lineage. Researchers can focus on evolution policy while evaluation stays outside the mutable surface and results remain tied to candidates and evaluation conditions. We instantiate AHE, Hyperagents, A-Evolve, and GEPA without modifying the framework core, keeping method-specific logic in recipes and operators. We evaluate them with MiniSWE and Codex on Terminal Bench 2 and $\tau^3$ Banking under fixed model and evaluator configurations. The largest observed overall pass@1 gain is 13.5 percentage points, while method rankings vary across settings and optimization gains do not always transfer to held-out tasks. RSIHub provides a common protocol for comparing evolution policies, inspectable candidate histories, and reusable components for developing new methods.
