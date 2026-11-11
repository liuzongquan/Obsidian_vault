---
title: "DOTRAG: Retrieval-Time Reasoning Along Paths"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18760"
tags: ["DotRAG", "GraphRAG", "检索召回97.78%"]
---

# DOTRAG: Retrieval-Time Reasoning Along Paths

提出免训练GraphRAG检索算法DotRAG，用LLM推理收敛搜索空间，MetaQA两跳召回97.78%。

[阅读原文](https://arxiv.org/abs/2605.18760)

## 内容

arXiv:2605.18760v2 Announce Type: replace-cross
Abstract: Graph Retrieval-Augmented Generation (GraphRAG) faces significant challenges in complex relational retrieval tasks, particularly in densely connected knowledge graphs where the number of possible paths grows rapidly with reasoning depth. Existing GraphRAG retrieval algorithms either rely on rigid, predefined heuristics to identify relevant graph context or employ costly LLM-based reasoning to guide graph traversal. To address these limitations, we propose DotRAG, a lightweight, training-free GraphRAG retrieval algorithm that uses large language model (LLM) reasoning to narrow the search space and recover task-relevant relational paths. During indexing, DotRAG constructs an entity-relation knowledge graph, generates a graph-wide overview summarizing its contents, and leverages graph reachability indexing to avoid expensive online graph traversals. At query time, the LLM uses this overview to identify promising graph regions and hypothesizes relationship sequences connecting graph information to the query. The LLM then performs targeted relational searches, using graph constraints to restrict the candidate pool progressively. On MetaQA 2-hop queries, DotRAG achieves 97.78% retrieval recall and 51.27% F1, compared to the best baseline scores of 34.74% and 6.33%, respectively. On STaRK-MAG, DotRAG achieves 85.07% recall on 2-hop queries while demonstrating greater computational efficiency than reasoning-based GraphRAG baselines, with 12.2x lower retrieval latency than HopRAG.
