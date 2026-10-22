---
title: "ChronoSynth: Constraint-Aware Question Synthesis over Temporal Knowledge Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29339"
tags: ["ChronoSynth", "时序知识图谱", "问题生成"]
---

# ChronoSynth: Constraint-Aware Question Synthesis over Temporal Knowledge Graphs

提出约束感知的时序知识图谱问题生成框架ChronoSynth，通过时序意图状态与模式记忆减少时间语义漂移。

[阅读原文](https://arxiv.org/abs/2610.29339)

## 内容

arXiv:2610.29339v1 Announce Type: cross
Abstract: Knowledge graph question generation (KGQG) generates natural-language questions from structured graph evidence and a target answer. When the input graph is temporal, a valid question must also preserve the answer field, time condition, reference event, and temporal order that determine the answer set. Existing KGQG methods and prompting baselines can produce fluent questions that alter these conditions, causing temporal semantic drift. This paper studies temporal KGQG as a constraint-preserving graph-to-question problem and proposes ChronoSynth, a memory-augmented and constraint-aware generation framework. ChronoSynth first constructs a Temporal Intent State to make the intended question semantics explicit. It then retrieves compatible typed question patterns from an indexed pattern memory, adapts them to the input graph, and validates the generated question. Validation feedback guides revisions when a supported inconsistency is detected. Experiments on CRONQUESTIONS and MultiTQ demonstrate state-of-the-art generation performance, with ablations supporting the contributions of its components.
