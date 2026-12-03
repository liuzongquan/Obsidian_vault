---
title: "Understanding the Evolution of Quantum Circuits via Agentic Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02678"
tags: ["EXAQC", "MCP", "谱系分析"]
---

# Understanding the Evolution of Quantum Circuits via Agentic Systems

将进化量子电路搜索记录存入SQLite并经MCP服务器暴露分析工具，供LLM Agent多步调查。

[阅读原文](https://arxiv.org/abs/2612.02678)

## 内容

arXiv:2612.02678v1 Announce Type: cross
Abstract: Evolutionary quantum architecture search can discover parameterized quantum circuits that outperform hand-designed templates, yet the search process itself remains largely opaque. A single run of EXAQC (Evolutionary eXploration of Quantum Circuits) generates thousands of genomes, each with a lineage, the mutation or crossover operator that produced it, and a full record of its fitness evaluations. In practice, this record is reduced to best-fitness curves and a handful of final circuits, and deeper questions are answered with one-off analysis scripts. These questions include which operators yield improvements, which gate structures recur, and whether a structural change caused a fitness gain. We propose treating the evolutionary record as a first-class, queryable artifact. We present a compact storage layer that persists each EXAQC experiment in a single SQLite database, and we empirically compare serialization and archival formats for genome payloads. On top of this layer, a Model Context Protocol (MCP) server exposes typed analysis tools for fitness and progress summaries, gate statistics, operator insertion rates, lineage traversal, genome and run comparison, and guarded SQL. Large language model agents can chain these tools into multi-step investigations, and researchers can verify each step. Through case studies, we show that agent-driven analysis reveals operator effectiveness, recurring entanglement patterns, and lineage dynamics that summary metrics miss. The result is a reusable interface which can significantly speed up the analysis and understanding of evolutionary quantum circuit design. The design methodology we present is also generic, and can easily be applied to any type of evolutionary search for similar benefits.
