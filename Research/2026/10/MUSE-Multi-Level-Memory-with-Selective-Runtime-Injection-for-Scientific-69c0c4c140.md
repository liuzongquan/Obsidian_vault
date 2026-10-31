---
title: "MUSE: Multi-Level Memory with Selective Runtime Injection for Scientific Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38332"
tags: ["MUSE", "多级记忆", "科学编码Agent"]
---

# MUSE: Multi-Level Memory with Selective Runtime Injection for Scientific Coding Agents

提出多级记忆加运行时选择性注入框架MUSE，在数值求解、内核优化与科研软件修复四基准上均优于记忆基线。

[阅读原文](https://arxiv.org/abs/2610.38332)

## 内容

arXiv:2610.38332v1 Announce Type: cross
Abstract: Historical experience can guide scientific coding at multiple levels, but task-level retrieval may miss implementation lessons that become relevant during execution. We introduce MUSE, a memory management framework combining multi-level memory with selective runtime injection for scientific coding agents. MUSE builds global, approach-level, and implementation-level memory from historical trajectories. At initialization, the agent receives global memory and problem-matched approach-level memory. During execution, current interactions are used to retrieve implementation-level memory. An LLM gate selects relevant experience and generates specific review advice, or skips injection. Across four benchmarks spanning numerical problem solving, kernel optimization, and scientific software repair, MUSE outperforms retrieval and memory baselines on all evaluation metrics. Ablations support the multi-level design and gated injection, while transfer experiments show that memory remains useful across kernel benchmarks. These results show that multi-level memory and selective runtime injection enable effective reuse of experience in scientific coding. Code is available at https://github.com/hr-jin/MUSE.
