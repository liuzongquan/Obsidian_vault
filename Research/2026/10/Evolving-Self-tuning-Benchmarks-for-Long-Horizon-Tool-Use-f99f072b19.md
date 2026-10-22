---
title: "Evolving Self-tuning Benchmarks for Long-Horizon Tool Use"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27307"
tags: ["TURTLE", "工具调用基准", "环境设计"]
---

# Evolving Self-tuning Benchmarks for Long-Horizon Tool Use

论文提出 TURTLE 无监督环境设计方法，用 LLM 智能体自演化工具使用基准，在 AppWorld 上困难任务占比提升 165%。

[阅读原文](https://arxiv.org/abs/2610.27307)

## 内容

arXiv:2610.27307v2 Announce Type: replace
Abstract: For AI assistants to move beyond simple chat interfaces and reliably assist users with applications like Gmail, Venmo, and Slack, we need to improve their tool-use capabilities. However, existing tool use benchmarks are still limited and difficult to scale because they rely on human supervision or are too domain-specific. To make data generation scalable, we propose, TURTLE (Tool Use Related Tasks with Long-Horizon Evolution), an Unsupervised Environment Design (UED) approach to evolve existing tasks using a proposer, a solver, and a feedback generator large language model agents. The proposer is rewarded for difficult yet solvable tasks based on the solver's empirical performance, and the feedback generator summarizes the solver's execution traces for the proposer to exploit. TURTLE produces evolving, self-tuning test suites adaptable to different environment requirements, from supporting user simulators and dense document retrieval to interacting across multiple apps. Empirical results on AppWorld, $\tau$-Bench, and AutomationBench using Gemma 4 31B-it show that the evolved tasks target the desired difficulty range (e.g., a 165% increase in the percentage of hard tasks on AppWorld), increase task diversity (in terms of reasoning and simultaneous tool interactions), and elicit a broader range of failure modes than the original tasks.
