---
title: "Peeling the Matryoshka: Extracting Ontological Structure from Retrieval Embeddings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41785"
tags: ["PEEL", "本体抽取", "MRL嵌入"]
---

# Peeling the Matryoshka: Extracting Ontological Structure from Retrieval Embeddings

发现MRL嵌入前缀长度与分类学粗细粒度对齐，提出PEEL用序嵌入探针与最小生成树解码taxonomic DAG，无需目标边监督可迁移。

[阅读原文](https://arxiv.org/abs/2610.41785)

## 内容

arXiv:2610.41785v1 Announce Type: new
Abstract: Taxonomy construction is essential for knowledge-intensive NLP yet remains costly: clustering-based methods (i) need careful per-corpus tuning and yield unstable hierarchies, while LLM-based pipelines (ii) depend on expensive task-specific training that does not transfer across domains. We report an empirical finding that bears on both: in Matryoshka Representation Learning (MRL) embeddings, where each leading prefix is itself a usable, coarser vector, prefix length aligns with the coarse-to-fine granularity of gold taxonomies; shuffled- and reverse-dimension controls isolate the alignment to the learned early prefix dimensions. The pattern holds across three architecturally distinct MRL models. To test whether this regularity is usable, we introduce PEEL (Peeling Embeddings to Extract Latent ontologies): a minimal probe over these frozen embeddings, trained once with an order-embedding objective that represents hierarchy as vector containment; a minimum spanning arborescence then decodes taxonomic DAGs. Using only a concept vocabulary (no documents), PEEL recovers taxonomic DAGs with high structural fidelity on two OLLM benchmarks, transferring to a new domain with no target-edge supervision. The end-to-end OLLM pipeline, which jointly discovers concepts and induces structure from document corpora, is reported as a cross-task reference. Pre-trained retrieval embeddings encode a decodable granularity gradient; a minimal probe renders it as explicit parent-child (is-a) structure.
