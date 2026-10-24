---
title: "The Value of Memory in Language Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31303"
tags: ["Agent记忆", "决策论", "LoCoMo"]
---

# The Value of Memory in Language Agents

提出决策论框架量化语言Agent记忆价值，分析原始历史到持久状态、使用与修订各环节的损失。

[阅读原文](https://arxiv.org/abs/2610.31303)

## 内容

arXiv:2610.31303v1 Announce Type: cross
Abstract: Memory enables language agents to carry useful distinctions from past experience into future decisions. Its value depends on which distinctions survive, whether a bounded agent can use them, and what can be recovered or revised as demands evolve. We develop a decision-theoretic framework that follows this value from raw history through persistent state, operational use, and costly recovery and revision. Original and retained value are expressed in units of avoided task loss; risk-cost frontiers describe attainable recovery and preservation across uses. Unknown demand yields value profiles, while interactive feedback changes the distribution of future work. A cost-aware simulation condition and five minimal counterexamples expose the roles of information timing, retrieval access, component interaction, feedback and demand uncertainty. In particular, a pointer with zero mutual information about the answer can still reduce the cost of exact recovery. Diagnostics on LoCoMo, a two-project update task and longitudinal cases exhibit failures of preservation, use and measurement. At fixed retrieved evidence, a saved ledger changes subsequent answers; at fixed agent outputs, an evaluator revision changes scores. The framework connects these distinctions to operational risk bounds and testable principles for allocating memory, preserving recovery options and revising evidence dependencies.
