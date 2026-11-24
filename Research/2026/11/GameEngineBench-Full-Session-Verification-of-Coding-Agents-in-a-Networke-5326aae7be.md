---
title: "GameEngineBench: Full-Session Verification of Coding Agents in a Networked Game Engine"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.03525"
tags: ["GameEngineBench", "编码Agent", "Unreal Engine"]
---

# GameEngineBench: Full-Session Verification of Coding Agents in a Networked Game Engine

提出基于UE5的110任务编码Agent基准与全会话验证，最佳配置pass@1仅46.4%。

[阅读原文](https://arxiv.org/abs/2607.03525)

## 内容

arXiv:2607.03525v3 Announce Type: replace-cross
Abstract: Coding agents face new challenges in game development, where they must produce code that is not only syntactically correct but also consistent with engine-managed lifecycle, state, and networking behavior. Existing game-development benchmarks, however, do not combine assertions over engine-based runtime states with cross-client consistency, failing to evaluate how well generated code adheres to the desired behavioral specifications. To address these limitations, we present GameEngineBench, a benchmark of 110 C++ implementation tasks derived from 9 existing Unreal Engine 5 projects. Each task requires an agent to implement missing behavior within an established gameplay architecture. We also introduce Full-Session Verification, a testing framework that injects hidden tests after the agent finishes and evaluates the resulting implementation inside Play-in-Editor (PIE) sessions, with networked client worlds in 71 tasks. The tests evaluate Unreal's game loop, actor lifecycle, subsystems, and replication stack while directly inspecting runtime state. In 53 tasks, 119 tests additionally inspect a distinct client world to determine whether the authoritative server state is correctly replicated. To our knowledge, this is the first coding benchmark to evaluate cross-client replication. Across 11 model-harness configurations, the best-scoring configuration achieves 46.4% pass@1, while 43 tasks remain unsolved by every evaluated configuration. These results demonstrate that compilation and shallow verification overestimate agents' ability to implement behavior that remains correct during full engine execution.
