---
title: "MemRR: Benchmarking Cross-Modal Referential Reasoning in Long-Term Multimodal Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40794"
tags: ["MemRR", "多模态记忆", "指代推理"]
---

# MemRR: Benchmarking Cross-Modal Referential Reasoning in Long-Term Multimodal Memory

发布MemRR长时多模态记忆基准，含2271个问答，最佳MLLM仅约0.6分。

[阅读原文](https://arxiv.org/abs/2611.40794)

## 内容

arXiv:2611.40794v1 Announce Type: new
Abstract: With the advancement of multimodal agents, existing benchmarks primarily focus on fact retrieval and aggregation, overlooking whether agents can maintain persistent associations among objects or events, and resolve evolving references across long-term interactions. To address this gap, we introduce MemRR, a new benchmark for cross-modal referential reasoning in long-term multimodal memory, comprising 10 scenarios and 2,271 QA pairs. MemRR extends the fact retrieval paradigm toward cross-modal entity association and dynamic semantic reasoning, requiring agents to resolve references and establish persistent associations across referents. It has three dimensions: reference resolution, referential understanding and semantic inference, and seven subcategories, assessing the abilities to identify the referents, understand relationships and reason over explicit or implicit visual evidence and cross-turn context. In benchmarking evaluations, the best-performing MLLM achieves a Judge score of about 0.6, revealing substantial challenges in cross-session evidence integration and referential reasoning. Memory agents struggle with referential reasoning tasks, with overall scores below 0.3, highlighting that the limitations of similarity-based retrieval and demonstrating that multimodal information retention is insufficient for effective referential reasoning. These findings motivate structural multimodal memory with long-context referential reasoning. Datasets and code are released at https://anonymous.4open.science/r/MemRR\_benchmarking-0E78/.
