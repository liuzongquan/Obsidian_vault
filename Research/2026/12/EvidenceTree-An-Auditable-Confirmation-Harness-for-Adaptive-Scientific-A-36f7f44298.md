---
title: "EvidenceTree: An Auditable Confirmation Harness for Adaptive Scientific Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02770"
tags: ["EvidenceTree", "e-values", "科学Agent"]
---

# EvidenceTree: An Auditable Confirmation Harness for Adaptive Scientific Agents

EvidenceTree用e-value与MCP工具对自适应科学Agent的确认流程做可审计控制，抑制假阳性支持。

[阅读原文](https://arxiv.org/abs/2612.02770)

## 内容

arXiv:2612.02770v1 Announce Type: new
Abstract: Agentic discovery systems choose experiments and revise hypotheses, making it difficult to tell whether a claim was tested on evidence that influenced its formulation. While e-processes allow sequential testing, optional stopping, replication, and online claims, their guarantees require each test and error level to be fixed before its outcome is revealed, an order not enforced in agent workflows. We introduce EvidenceTree, an auditable confirmation harness based on e-values that supplies this control through typed Model Context Protocol (MCP) tools: the LLM may explore freely, but credentials and held-out outcomes stay behind a host-side provider interface until a claim is registered. Its compiler, a deterministic schema-checked routine, lowers typed claim, provider, and host-policy records into versioned intermediate representations and rejects incompatible plans. The ledger service then binds the plan to a resource and error level, retains every result, and replays its history exactly. In an all-null adaptive-search audit, retaining every result keeps false support below the declared level as retries grow, whereas an ablation that resets the e-value after inconclusive evidence does not. In a live hyperparameter search where every observation is a fresh training run, claims confirmed through EvidenceTree produced no false support in 150 matched episodes.
