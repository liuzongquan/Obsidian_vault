---
title: "MemForest: Write-Efficient Agent Memory with Decoupled Extraction and Hierarchical View Maintenance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.23986"
tags: ["MemForest", "Agent记忆", "视图维护"]
---

# MemForest: Write-Efficient Agent Memory with Decoupled Extraction and Hierarchical View Maintenance

MemForest将记忆视图组织为时间有序树并按子节点重算，建记忆比EverMemOS快4.7至8.8倍。

[阅读原文](https://arxiv.org/abs/2605.23986)

## 内容

arXiv:2605.23986v4 Announce Type: replace-cross
Abstract: Long-lived LLM agents maintain semantic views, such as fact records, profiles, and summaries, over a growing interaction history. Maintaining these views is a principal cost of agent memory: ingesting one conversation takes 15--53 minutes with leading memory systems, and most of this time lies on chains of dependent LLM calls that additional LLM capacity barely shortens. Because an LLM-generated view admits no delta rule, existing designs either serialize writes around revising views or give up fresh, reusable views. We present \textbf{MemForest}, which treats every view as a result derived from durable facts and recomputes it only from its children in a time-ordered tree. The dependency depth of view refresh then follows tree height rather than history length. Facts are extracted independently of existing memory, shared ancestors are refreshed once per batch, and independent views refresh in parallel. At query time, links from facts to trees recover details that compact views omit, and materialized interval views are reused for time-range aggregation. Against six released systems, MemForest builds memory \(4.7\times\) faster than EverMemOS on LongMemEval-S and \(8.8\times\) faster on LoCoMo. With Qwen3-30B, it matches EverMemOS on LoCoMo (84.1\%) and attains the highest LongMemEval-S accuracy (81.8\%).
