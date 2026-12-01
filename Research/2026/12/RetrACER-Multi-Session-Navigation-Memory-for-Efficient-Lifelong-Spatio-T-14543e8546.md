---
title: "RetrACER: Multi-Session Navigation Memory for Efficient Lifelong Spatio-Temporal Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40911"
tags: ["RetrACER", "导航记忆", "多会话问答"]
---

# RetrACER: Multi-Session Navigation Memory for Efficient Lifelong Spatio-Temporal Reasoning

提出RetrACER多会话导航记忆系统，用地点级时空记忆与类型意图证据计划做长期问答。

[阅读原文](https://arxiv.org/abs/2611.40911)

## 内容

arXiv:2611.40911v1 Announce Type: new
Abstract: Robots that revisit an environment accumulate experiences that help answer questions about its past, such as whether a place is more crowded than on a previous visit or whether the robot used a different building entrance. Such questions require retaining observations across visits and efficiently retrieving evidence for comparison. We introduce Retrieval-Augmented Cross-session Efficient Embodied Reasoning (RetrACER), a multi-session navigation memory system for efficient lifelong spatio-temporal reasoning. Place-Addressed Spatio-Temporal Memory (PAST-Mem) provides place-level memory scoping through a spatial index decoupled from detailed observations, bounding index entries per place while preserving evidence across visits. At the record level, Type-Intent Evidence Plans use query type and intent to select and process records through semantic, geometric, and temporal operations, avoiding iterative Large Language Model (LLM)-directed tool calls. To evaluate reasoning across long-term experiences, we introduce Multi-Session Navigation Question Answering (MS-NaVQA), a benchmark covering historical observations, events, and comparisons. With a locally hosted 9B model, RetrACER achieves the highest question accuracy among the evaluated methods on both single-session benchmarks and MS-NaVQA, while reducing query latency and token usage.
