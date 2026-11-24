---
title: "TraceDance: An Automated System for Building Agent Behavior Benchmarks from Real-World Agent Deployment Traces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.33295"
tags: ["TraceDance", "行为基准", "部署轨迹"]
---

# TraceDance: An Automated System for Building Agent Behavior Benchmarks from Real-World Agent Deployment Traces

提出TraceDance，从真实部署轨迹自动构建针对特定不良行为的智能体基准，九款前沿模型平均通过率仅26.7%。

[阅读原文](https://arxiv.org/abs/2609.33295)

## 内容

arXiv:2609.33295v2 Announce Type: replace
Abstract: An agent can complete a task while exhibiting undesirable behavior during execution. Developers need tests for the specific behaviors encountered in deployment, beyond fixed benchmark suites. We present TraceDance, an agent system that constructs targeted benchmarks from deployment traces for user-specified undesirable behaviors. For efficient construction, Anchor-and-Confirm combines programmable retrieval with candidate-level confirmation by a Flash large language model (LLM), while the Anchor Synthesis Loop generates and revises specifications for custom behaviors. The benchmarks use decision-point continuation to evaluate an LLM's next turn at a recorded decision point with a behavior-specific rubric, without a reference answer or environment replay. Experiments in coding and general tool use draw on 252,557 sessions and produce 107 benchmarks with 4,125 instances, fulfilling 95.3% of build-target requests. Both human annotators confirm the requested behavior in 84% of sampled instances, and the automated grader's agreement with human pass/fail judgments is comparable to that between the annotators. Nine frontier LLMs achieve a mean pass rate of only 26.7%, showing that they still struggle to respond appropriately at the evaluated decision points. Analysis across behavior-specific benchmarks further reveals weaknesses in how current LLMs behave as agents. By turning deployment problems into targeted benchmarks, TraceDance could serve as a key component of the recursive self-improvement (RSI) loop.
