---
title: "GRISP: Guided Recurrent IRI Selection over SPARQL Skeletons"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.21133"
tags: ["GRISP", "SPARQL", "知识图谱问答"]
---

# GRISP: Guided Recurrent IRI Selection over SPARQL Skeletons

GRISP用微调小模型生成SPARQL骨架并回溯填充实体，在Wikidata与Freebase基准上优于微调方法。

[阅读原文](https://arxiv.org/abs/2604.21133)

## 内容

arXiv:2604.21133v3 Announce Type: replace
Abstract: We present GRISP (Guided Recurrent IRI Selection over SPARQL Skeletons), a novel SPARQL-based question-answering method over knowledge graphs using a fine-tuned small language model (SLM). Given a natural-language question, the method uses the SLM to generate natural-language SPARQL query skeletons, and then resolves their natural-language placeholders using a backtracking search that retrieves and re-ranks knowledge graph items under knowledge graph constraints. The SLM is jointly trained on skeleton generation and re-ranking data generated from question-query pairs. We evaluate the method on common Wikidata and Freebase benchmarks, and achieve better results than other strong fine-tuning-based methods in a comparable setting.
