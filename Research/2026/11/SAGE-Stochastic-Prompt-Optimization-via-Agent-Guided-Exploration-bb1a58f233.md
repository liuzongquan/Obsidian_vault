---
title: "SAGE: Stochastic Prompt Optimization via Agent-Guided Exploration"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.18902"
tags: ["SAGE", "提示优化", "多智能体"]
---

# SAGE: Stochastic Prompt Optimization via Agent-Guided Exploration

提出SPO框架与SAGE多智能体提示优化，在心理健康聊天机器人A/B测试中提升留存。

[阅读原文](https://arxiv.org/abs/2606.18902)

## 内容

arXiv:2606.18902v3 Announce Type: replace
Abstract: Context engineering has emerged as a primary lever for improving AI systems without parameter updates. Recent work showing that textual gradients do not function as real gradients motivates treating automatic prompt optimization (APO) as black-box search. We introduce SPO (Stochastic Prompt Optimization), a framework for stochastic search over prompt space, and compare three strategies of increasing sophistication: error-informed random search, a genetic algorithm with evolutionary operators, and SAGE (SPO via Agent-Guided Exploration), a multi-agent pipeline with diagnostic code execution. Across three benchmarks, no single strategy dominates; effectiveness depends on the interaction of landscape structure with error type. We further deploy SAGE on a mental-health chatbot under a continuous optimization paradigm, where it compounds eight cycles of individually-noisy A/B tests into a statistically robust gain in next-day retention. We argue that coupling qualitative diagnosis with quantitative validation is what makes agentic optimization effective for open-ended task-oriented dialogue.
