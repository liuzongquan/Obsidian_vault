---
title: "Causal Chain of Thought: Mitigating Attention Leakage via Context Isolation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31639"
tags: ["CausalCoT", "思维链", "注意力泄漏"]
---

# Causal Chain of Thought: Mitigating Attention Leakage via Context Isolation

提出CausalCoT，将问题分解为DAG原子子问题并在仅含直接父节点的隔离上下文中推理，中间步骤因果敏感性平均提升12个百分点。

[阅读原文](https://arxiv.org/abs/2610.31639)

## 内容

arXiv:2610.31639v1 Announce Type: cross
Abstract: Chain-of-thought (CoT) prompting elicits step-by-step rationales that appear to explain model predictions, but there is no guarantee these steps causally drive the final answer. In standard autoregressive generation, dense attention allows each reasoning step to attend to the full context, enabling the model to derive answers through direct lookup while generating plausible-sounding but post-hoc justifications. We introduce CausalCoT, an inference framework that enforces causal transparency by decomposing problems into a directed acyclic graph of atomic sub-questions, evaluating each node in an isolated context containing only its direct causal parents. This Markovian structure removes attention pathways to non-parent content, making downstream predictions sensitive to local reasoning rather than global context leakage. Across a diverse suite of reasoning benchmarks, CausalCoT preserves competitive predictive performance while improving explanation faithfulness, increasing causal sensitivity of intermediate reasoning steps by an average of 12 and up to 21 percentage points over the strongest baseline. The structured dependency graph additionally enables test-time interventions in which local corrections propagate predictably through downstream reasoning.
