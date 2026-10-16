---
title: "OntoAct: Hypothesis-Based Neuro-Symbolic Agents through Ontological Abstraction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21983"
tags: ["OntoAct", "神经符号", "本体抽象"]
---

# OntoAct: Hypothesis-Based Neuro-Symbolic Agents through Ontological Abstraction

提出本体抽象驱动的神经符号智能体OntoAct，并构建隐性故障维修基准Tacit-FLE。

[阅读原文](https://arxiv.org/abs/2610.21983)

## 内容

arXiv:2610.21983v1 Announce Type: new
Abstract: Learning from experience requires recovering reusable knowledge and determining when it applies to a new situation. We introduce OntoAct, a hypothesis-based neuro-symbolic framework built on ontological abstraction. OntoAct turns individual experiences into axioms over entity types, relations, and conditions, making their underlying patterns reusable across situations. A large language model (LLM) uses this world knowledge to propose hypotheses and actions, while a symbolic verifier assesses their supporting conditions against current observations. Verification identifies missing evidence, and new observations and intervention outcomes update hypothesis assessments and guide subsequent actions. We also introduce Tacit-FLE, a benchmark built on the Factorio Learning Environment (FLE) for diagnosing and repairing hidden faults in existing factories using inherited operational records. Its synthetic maintenance corpus distributes evidence across records, and an executed repair may leave the fault unresolved, requiring agents to reassess their diagnoses through interaction. Across Tacit-FLE, Mars, and ALFWorld, OntoAct achieves leading task performance with efficient interaction and inference.
