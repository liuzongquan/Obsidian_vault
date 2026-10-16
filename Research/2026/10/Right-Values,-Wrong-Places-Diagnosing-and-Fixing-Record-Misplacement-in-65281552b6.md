---
title: "Right Values, Wrong Places: Diagnosing and Fixing Record Misplacement in LLM-Generated JSON"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.25358"
tags: ["JSONPlacement", "JSON生成", "记录错位"]
---

# Right Values, Wrong Places: Diagnosing and Fixing Record Misplacement in LLM-Generated JSON

提出JSONPlacement任务诊断LLM生成JSON的记录错位与层级实现错误，通过对齐输入遍历与改用记录级路径两种干预基本消除对应错误。

[阅读原文](https://arxiv.org/abs/2608.25358)

## 内容

arXiv:2608.25358v2 Announce Type: replace
Abstract: Large language models can generate valid JSON that preserves field values yet binds them to the wrong records or hierarchy levels. We introduce JSONPlacement, a controlled task supplying all values and assignment rules for transforming flat records into hierarchical JSON. Across six open-weight models, we identify two error types: record-assignment errors and hierarchy-realization errors. Whole-record moves account for 98.6% of strictly traceable synthetic misplacements. We predict that aligning input with target traversal should reduce assignment errors, while replacing nested output with record-level paths should reduce hierarchy errors. With predictions fixed before generating new instances, we test both interventions separately and together. On synthetic instances, each nearly eliminates its targeted error while leaving the other. Combined, they achieve exact matches for three 8-12B models on all new synthetic instances and a real-data validation set. These findings motivate evaluating record placement explicitly and jointly designing input organization and output representation to preserve value-path bindings.
