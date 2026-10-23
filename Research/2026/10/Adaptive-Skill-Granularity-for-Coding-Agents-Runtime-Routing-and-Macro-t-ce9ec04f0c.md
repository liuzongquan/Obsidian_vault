---
title: "Adaptive Skill Granularity for Coding Agents: Runtime Routing and Macro-to-Micro Recovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31461"
tags: ["技能粒度", "编码Agent", "运行时路由"]
---

# Adaptive Skill Granularity for Coding Agents: Runtime Routing and Macro-to-Micro Recovery

提出自适应技能粒度框架，运行时在宏技能与原子工具调用间路由，并支持宏到微的失败恢复。

[阅读原文](https://arxiv.org/abs/2610.31461)

## 内容

arXiv:2610.31461v1 Announce Type: new
Abstract: Reusable skills allow large language model agents to package task-specific procedures, tool affordances, and execution guidance into modular units. Prior work has largely studied how agents retrieve, compose, or synthesize skills before execution. In coding agents, however, execution poses an additional runtime control problem: the same task may be solved through primitive tool calls, macro skills, or hybrid execution that starts with a macro and falls back to micro-level recovery. We introduce Adaptive Skill Granularity, a framework that treats skill granularity as an action-abstraction policy conditioned on task structure, execution state, and macro-skill failures. The system combines a feature-based granularity controller and a finite-state recovery executor. We evaluate the framework with a deterministic coding-agent protocol using verifier-defined success, total cost, and process metrics such as macro adoption, failure recovery, route match, and transition correctness. Results show that fixed macro execution is efficient when applicable but brittle under mismatch, while runtime routing and explicit macro-to-micro recovery improve robustness and recover controlled macro failures that fixed-granularity execution leaves unresolved. Our findings suggest that skill libraries for coding agents should be treated not only as retrievable resources, but also as controllable, verifiable, and recoverable execution abstractions.
