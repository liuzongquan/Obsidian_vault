---
title: "E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05645"
tags: ["E2Mem", "Agent记忆", "2.7倍压缩"]
---

# E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries

提出E2Mem按语义边界划分记忆单元并推理驱动构建，实现2.7倍上下文压缩且准确率提升。

[阅读原文](https://arxiv.org/abs/2612.05645)

## 内容

arXiv:2612.05645v1 Announce Type: new
Abstract: Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and isolated sentences or fixed-length chunks, ignoring cross-turn semantic dependencies and leading to severe redundancy and fragmentation. To address these issues, we propose \textbf{E2Mem}, an efficient evolution paradigm for agentic memory via \textit{Reasoning within Semantic Boundaries}. E2Mem redefines the basic memory unit from isolated chunks to segments partitioned by semantic boundaries, ensuring semantic continuity and preserving information integrity during memory construction. Building upon these semantic boundaries, we introduce a reasoning-driven memory construction mechanism that empowers agents to autonomously explore optimal memory construction strategies, replacing rigid pre-defined constraints. Finally, reinforcement learning (RL) is integrated to enhance the agent's memory refinement capabilities. Experimental results on the LongMemEval benchmark demonstrate that E2Mem achieves a 2.7$\times$ context compression ratio, substantially reducing memory cost while still outperforming strong baselines in accuracy (i.e., 4.1\%$\sim$47.0\% gains).
