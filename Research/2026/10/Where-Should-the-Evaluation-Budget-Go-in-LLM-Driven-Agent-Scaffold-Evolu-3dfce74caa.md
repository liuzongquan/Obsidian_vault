---
title: "Where Should the Evaluation Budget Go in LLM-Driven Agent Scaffold Evolution?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37276"
tags: ["评估预算", "Agent支架", "配对淘汰"]
---

# Where Should the Evaluation Budget Go in LLM-Driven Agent Scaffold Evolution?

研究LLM Agent支架进化中评估预算分配，提出稀疏搜索反馈加定向最终确认的框架，在多数设置以约一半评估单元取得更高平均性能。

[阅读原文](https://arxiv.org/abs/2610.37276)

## 内容

arXiv:2610.37276v1 Announce Type: cross
Abstract: Large language model (LLM)-driven agent scaffold evolution improves agent workflows through iterative candidate generation and evaluation. Evaluation both guides subsequent search and determines the final scaffold, but evaluating every candidate on the full task set incurs substantial execution costs. We investigate how evaluation budgets can be allocated across these two roles. Our experiments show that sparse feedback can sustain productive evolution, while additional targeted evaluation improves final selection. Replay analyses further show that shared informative items and a common scoring reference support comparisons among closely matched candidates. Motivated by these findings, we propose \method, an evaluation allocation framework that combines sparse search-time feedback with targeted final confirmation. A short fully evaluated warm-up establishes a shared informative core and calibrates a response model whose item parameters remain fixed during search. After search, \method refits the model and applies paired successive halving, reusing accumulated observations and executing only missing evaluations. Across four benchmarks and two evolution frameworks, \method achieves higher mean performance than full evaluation in most settings while using approximately half as many evaluation cells.
