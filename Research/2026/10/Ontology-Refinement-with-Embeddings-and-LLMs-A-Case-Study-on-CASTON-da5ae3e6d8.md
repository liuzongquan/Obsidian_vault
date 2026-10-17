---
title: "Ontology Refinement with Embeddings and LLMs: A Case Study on CASTON"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21466"
tags: ["本体精炼", "CASTON", "嵌入模型"]
---

# Ontology Refinement with Embeddings and LLMs: A Case Study on CASTON

论文在铸造领域本体 CASTON 上结合微调本体嵌入与 LLM 做本体精炼，六个高置信修复建议均被两名专家接受。

[阅读原文](https://arxiv.org/abs/2610.21466)

## 内容

arXiv:2610.21466v1 Announce Type: new
Abstract: Ontologies are widely used to represent and organize complex knowledge in domains such as biomedicine and healthcare. However, constructing reliable ontologies remains challenging, as class hierarchies, whether manually or automatically constructed, may contain subtle subsumption errors that require careful refinement. We study this problem in CASTON, a casting-domain ontology, and present a lightweight but scalable refinement workflow that combines a fine-tuned ontology embedding model with Large Language Models (LLMs). The embedding model is used to extract a limited number of candidate axioms for refinement together with possible replacement candidates, and an LLM then returns repair suggestions. In a small expert evaluation, the default configuration using a CASTON-fine-tuned OnT embedding model and Qwen3-8B produced reliable high-confidence repairs: all six high-confidence replacements were accepted by both domain experts. The implementation is available at https://github.com/HuiYang1997/OntRefine.
