---
title: "XLA from the Trenches: Correctness on TPU Workloads at Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00624"
tags: ["XLA:TPU", "编译器正确性", "模糊测试"]
---

# XLA from the Trenches: Correctness on TPU Workloads at Scale

介绍XLA:TPU规模化正确性验证方法，结合模糊测试与智能体集群已推动修复142个编译器bug。

[阅读原文](https://arxiv.org/abs/2611.00624)

## 内容

arXiv:2611.00624v1 Announce Type: new
Abstract: Accelerating modern foundational models has pushed domain-specific compilers toward increasingly complex, multi-tiered optimization pipelines. However, this heavy optimization focus introduces delicate tradeoffs between peak execution performance and correctness. Subtle codegen defects can trigger numerical degradation and memory or buffer corruption, invalidating multi-million-dollar training runs and degrading live serving quality without raising obvious compiler errors. In this paper, we present a battle-tested methodology for verifying and triaging Google's XLA:TPU compiler at hyperscale. We leverage fuzzing techniques, combining synthetic program generation with real production traces, while orchestrating AI agent swarms to autonomously generate stress tests, reproduce failures, and draft fixes. To pinpoint root causes in full workloads, we pair this with a hierarchical differential pipeline that bisects large graphs down to individual failing operations inside fused kernels. Deployed in production, our framework has already driven the resolution of over 142 compiler bugs (with 103 additional findings under review), from which we distill pragmatic lessons learned.
