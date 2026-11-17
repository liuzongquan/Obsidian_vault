---
title: "AgentGA: Evolving Code Solutions in Agent-Seed Space"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.14655"
tags: ["AgentGA", "代码生成", "DeepSeek V4"]
---

# AgentGA: Evolving Code Solutions in Agent-Seed Space

提出AgentGA在agent种子空间做进化搜索优化自主编码运行，16个Kaggle任务平均超出人类比例71.13%。

[阅读原文](https://arxiv.org/abs/2604.14655)

## 内容

arXiv:2604.14655v3 Announce Type: replace
Abstract: We present AgentGA, a framework that evolves autonomous code-generation runs by optimizing the agent seed: the task prompt plus optional parent archives that initialize a fresh workspace. The outer loop searches over reusable starting conditions rather than editing code directly. Each generation launches a fresh autonomous run in an isolated workspace, while selected parent archives provide inherited artifacts that descendants can inspect and reuse. AgentGA couples a population-level genetic algorithm with long-horizon agents, deterministic 1:1 elite tournaments, and online operator allocation through a modified Hedge controller. We evaluate the approach for tabular AutoML on the 16-competition Weco-Kaggle Lite benchmark, including model-matched AIDE and AutoGluon comparisons. AgentGA with DeepSeek V4 Flash (0731) achieves 71.13% mean Exceeds % of Human, compared with 57.61% for model-matched AIDE and 57.89% for AutoGluon, outranking AIDE on 14/16 tasks. A control that removes inheritance, in which every agent starts from scratch, reaches 65.76% under AgentGA's stopping rule and 67.25% at the full budget, above a single long-lived agent (61.20%) and below AgentGA. These descriptive results support agent-seed optimization as a practical design choice for autonomous code-search systems, without isolating the causal contribution of inheritance.
