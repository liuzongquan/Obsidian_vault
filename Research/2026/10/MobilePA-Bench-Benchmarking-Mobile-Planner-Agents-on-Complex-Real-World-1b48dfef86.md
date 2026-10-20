---
title: "MobilePA-Bench: Benchmarking Mobile Planner Agents on Complex Real-World Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.23035"
tags: ["MobilePA-Bench", "移动规划智能体", "Qwen3.8-27B"]
---

# MobilePA-Bench: Benchmarking Mobile Planner Agents on Complex Real-World Tasks

发布MobilePA-Bench，含1705任务与212个移动工具，按工具使用、记忆、技能与子智能体协同评测规划智能体并训练Qwen3.8-27B基线。

[阅读原文](https://arxiv.org/abs/2608.23035)

## 内容

arXiv:2608.23035v3 Announce Type: replace
Abstract: Mobile planning requires a central agent to coordinate tools, persistent user context, reusable procedures, and specialized sub-agents while adapting to execution feedback. Evaluating these workflows requires distinguishing task completion from compliance with prescribed resource and procedural requirements. We introduce \textbf{MobilePA-Bench}, a benchmark comprising 1,705 tasks across eight query task domains and 212 mobile tools in a stateful simulated environment. It combines three features: (1) unified capability coverage, profiling Tool Use, Memory Usage, Skill Usage, and Sub-agent Collaboration under a common mobile protocol; (2) evidence-aligned verification, matching each task to a fixed tool-call, state-change, or interaction-behavior checker rather than imposing one completion criterion on all tasks; and (3) capability-gated evaluation, requiring task completion alongside prescribed memory checks and, in skill-only routing, complete route loading before business-tool use. With MobilePA-Bench, we systematically evaluate open- and closed-weight LLMs, revealing capability-specific weaknesses in complex mobile task execution. Fine-grained analyses distinguish failures in resource retrieval and procedural compliance from downstream execution errors, providing diagnostic insights beyond aggregate task-success rates. We further train a Qwen3.8-27B baseline with online reinforcement learning in the sandbox, whose improved performance provides initial evidence of the environment's utility for planner development.
