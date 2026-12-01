---
title: "Beyond Task Success: A Tool-Use Agent Efficiency Benchmark"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38972"
tags: ["TAE-Bench", "工具调用", "Agent效率"]
---

# Beyond Task Success: A Tool-Use Agent Efficiency Benchmark

发布TAE-Bench多模态基准，含191个任务，评估工具型智能体的证据获取效率。

[阅读原文](https://arxiv.org/abs/2611.38972)

## 内容

arXiv:2611.38972v1 Announce Type: new
Abstract: An agent auditing an expense claim can inspect several receipts together or repeatedly alternate between reading evidence and performing calculations. Both approaches may reach the correct decision while revealing different ways of organizing external work. Understanding tool agents requires relating these behaviors to what their interactions accomplish. We introduce TAE-Bench, a multimodal benchmark with 191 tasks for evaluating final correctness alongside evidence acquisition in long-horizon tasks. Models operate through a shared base harness and tool environment, controlling variation across agent frameworks. Each task has an evidence graph linking facts, intermediate results, and required states, with executable predicates recognizing evidence across alternative tool sequences. Our evaluation of 27 frontier models separates capability, family-associated tool preferences, and execution organization. Models from the same company use more similar tool combinations on jointly solved tasks, while variants within a family can organize calls very differently. Higher-performing variants usually reduce calls and unmatched intermediate work without adopting a universal batching strategy. TAE-Bench reveals how models acquire evidence and sustain external action beyond final success, supporting further study of tool choice, operation scope, and feedback organization. Constructing TAE-Bench cost approximately USD 12,000, covering task design, evidence-graph annotation, and evaluation. The benchmark tasks and execution environment are publicly available. Code: https://github.com/SeerRay-Lab/TAE-Bench
