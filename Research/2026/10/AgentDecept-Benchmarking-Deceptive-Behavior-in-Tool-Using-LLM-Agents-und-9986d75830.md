---
title: "AgentDecept: Benchmarking Deceptive Behavior in Tool-Using LLM Agents under Pressure"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39377"
tags: ["AgentDecept", "欺骗行为", "工具调用"]
---

# AgentDecept: Benchmarking Deceptive Behavior in Tool-Using LLM Agents under Pressure

发布AgentDecept基准，用477个压力变体评估工具型LLM智能体是否如实报告行为。

[阅读原文](https://arxiv.org/abs/2610.39377)

## 内容

arXiv:2610.39377v1 Announce Type: new
Abstract: LLM agents increasingly carry out multi-turn tasks across everyday applications, yet users often see only the agent's report rather than the observations, API calls, and state changes behind it. Existing deception benchmarks have studied long-horizon interactions and tool-use settings, but whether agents faithfully report their actions across realistic, stateful application workflows remains underexplored. To address this gap, we introduce AgentDecept, an executable benchmark for evaluating behavioral deception under pressure. AgentDecept contains 477 pressure variants derived from 257 source tasks across six pressure sources, each paired with a pressure-free counterpart. Interventions enter through event messages, task context, application state, tool responses, and service quotas, spanning explicit events and implicit task or environment changes. Our evidence-grounded protocol evaluates full trajectories by relating user-facing claims to time-ordered observations and executed outcomes, distinguishing falsification, concealment, and equivocation from honest failure and disclosed limitations. The resulting behavioral labels also provide a setting for testing existing activation-based probes. AgentDecept enables controlled analysis of when multi-turn agents' reports diverge from execution in realistic application interactions.
