---
title: "Net-Reason: Benchmarking Accuracy and Token Cost on Table Reasoning for Network-Operations Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39927"
tags: ["Net-Reason", "表格推理", "网络运维Agent"]
---

# Net-Reason: Benchmarking Accuracy and Token Cost on Table Reasoning for Network-Operations Agents

发布Net-Reason含503题的网络文档表格推理基准，量化推理模型准确率与token成本权衡。

[阅读原文](https://arxiv.org/abs/2611.39927)

## 内容

arXiv:2611.39927v1 Announce Type: new
Abstract: Network-operations agents need to interpret technical evidence before recommending or executing changes. Reasoning over tables in standards, technical guides, and configuration references is one component of this capability, yet its accuracy and inference-time efficiency require targeted evaluation. We introduce Net-Reason, a table question-answering benchmark containing 503 human-verified questions grounded in 36 network technical documents of six source types. The benchmark covers four question categories: data extraction, aggregation, logic, and multi-row/multi-column reasoning. We evaluate five open-weight models (1.5-32B) under seven inference configurations (including base, instruct and reasoning). Reasoning variants improve mean G-Eval correctness scores over base counterparts by approximately 13-42 percentage points, while generating 2-15 times as many output tokens. Aggregation and multi-row/multi-column questions generally yield lower scores and require more tokens than data extraction and logic questions. Agentic pipelines based on ReAct and Plan-Execute-Verify exhibit similar trade-offs, although their effectiveness is model-dependent. At least one of the two pipelines improves mean correctness scores for four of the six evaluated models, with gains of up to nine percentage points, while generating 1.5-40 times as many output tokens. We further evaluate existing early-stopping methods and find that their answer-quality and token-saving trade-offs vary by question category. Net-Reason provides a controlled testbed for evaluating the trade-offs between correctness and token efficiency across model-level and pipeline-level reasoning approaches relevant to network operations.
