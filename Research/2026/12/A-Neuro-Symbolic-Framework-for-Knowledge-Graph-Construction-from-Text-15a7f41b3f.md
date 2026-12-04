---
title: "A Neuro-Symbolic Framework for Knowledge Graph Construction from Text"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04731"
tags: ["NEF", "知识图谱构建", "神经符号"]
---

# A Neuro-Symbolic Framework for Knowledge Graph Construction from Text

提出神经符号四阶段管线NEF从文本抽取RDF三元组，在DBpedia-WebNLG上宏F1 0.628，超过GPT-4o六样本基线。

[阅读原文](https://arxiv.org/abs/2612.04731)

## 内容

arXiv:2612.04731v1 Announce Type: cross
Abstract: Large Language Models have recently shown to be able to generate fluent and consistent triples from text. However, the Knowledge Graph Construction task remains challenging with an underlying ontology and knowledge graph. In this paper, we present the Neural Extraction Framework (NEF), a hybrid neuro-symbolic pipeline for extracting grounded RDF triples from unstructured text. NEF decomposes the task into four stages: LLM-based triple extraction, deterministic entity linking through a surface-form index, embedding-based predicate retrieval over the ontology, and an ontology-aware disambiguation step that selects the final grounded triple from validated candidates. We evaluate NEF on the DBpedia-WebNLG task from the Text2KGBench benchmark, where it achieves a macro F1 of 0.628, outperforming the matched GPT-4o six-shot baseline as well as all the other systems considered in our comparison. By combining relevant few-shot retrieval, symbolic grounding, and bounded self-correction, our approach yields a practical and reproducible architecture for knowledge graph augmentation.
