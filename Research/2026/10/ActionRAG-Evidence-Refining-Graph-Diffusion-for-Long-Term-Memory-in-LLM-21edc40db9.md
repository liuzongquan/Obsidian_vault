---
title: "ActionRAG: Evidence-Refining Graph Diffusion for Long-Term Memory in LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32752"
tags: ["ActionRAG", "图记忆", "长时记忆"]
---

# ActionRAG: Evidence-Refining Graph Diffusion for Long-Term Memory in LLM Agents

提出图扩散式证据精炼的长期记忆架构ActionRAG，MemoryAgentBench平均准确率55.1%，比最强基线高5.4点。

[阅读原文](https://arxiv.org/abs/2610.32752)

## 内容

arXiv:2610.32752v1 Announce Type: new
Abstract: LLM agents need long-term memory that can recover precise and mutually consistent evidence from growing interaction histories, particularly when answers depend on relations among facts rather than isolated semantic matches. Current memory pipelines remain vulnerable at two stages: indexing errors can fragment repeated entities or merge distinct ones, and online retrieval often treats initial similarity scores as final even when the surrounding graph provides evidence for revising them. We introduce ActionRAG, a graph memory architecture that couples cautious indexing with query-time graph retroevaluation. Its indexing pipeline reconciles type labels and applies tiered entity resolution. Given a query, dual-channel entity and triple retrieval forms an initial evidence set and induces a bounded local graph. Query-conditioned receiver-normalized diffusion refines triple scores using local path structure. Seed protection, hub-penalized flux, and triple materialization preserve direct evidence while recovering missed connections. We evaluate ActionRAG on MemoryAgentBench (MAB), which tests accurate retrieval, conflict resolution, long-range understanding, and test-time learning. Across its eight deterministic-scoring columns, ActionRAG achieves 55.1 average accuracy, improving over the strongest retrieval-based memory baseline by 5.4 points. Under MAB's query-time cost accounting, mean synthesis cost stays below \$0.001 per query on the four reported cost columns, and the sum of separately measured retrieval-side p99 components is 440.7 ms on our consumer Apple Silicon setup.
