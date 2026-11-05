---
title: "TraceCAD: Trace-Guided Repair for Agentic CAD Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03062"
tags: ["TraceCAD", "CAD生成", "修复记忆"]
---

# TraceCAD: Trace-Guided Repair for Agentic CAD Generation

提出TraceCAD用持久状态与依赖域局部搜索修复LLM CAD智能体生成过程中的失败。

[阅读原文](https://arxiv.org/abs/2608.03062)

## 内容

arXiv:2608.03062v2 Announce Type: replace
Abstract: LLM-based CAD agents produce executable parametric programs, but their correction loops may lose evidence about satisfied requirements, faulty operations, and prior repairs. We introduce TraceCAD, a recovery layer that links requested features, modeling steps, failure evidence, and candidate outcomes as persistent state. TraceCAD diagnoses likely faulty operations, searches bounded edits in their dependency regions, validates candidates through execution and preservation checks, and retains successful and failed repair outcomes in reusable skill memory. On DeepCAD-derived benchmarks with 200-model ablations and a 1K-model comparison, TraceCAD achieves competitive geometric quality in terms of IoU, Chamfer distance, and Hausdorff distance. Removing persistent state nearly halves recovery score; removing localized search more than doubles geometric regression and doubles code-agent invocations. Initializing the skill store on disjoint training models further reduces retries, token cost, and latency. These results demonstrate that persistent, localized, and reusable recovery improves final CAD quality and repair reliability.
