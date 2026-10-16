---
title: "Beyond ICD Codes: Semantic IDs for Generative Medical Coding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19301"
tags: ["SemICD", "ICD编码", "语义ID"]
---

# Beyond ICD Codes: Semantic IDs for Generative Medical Coding

提出 SemICD 让 LLM 生成层次聚类得到的语义 ID 而非 ICD 码，MIMIC 上 Micro-F1 提升 1.34-8.00 点。

[阅读原文](https://arxiv.org/abs/2610.19301)

## 内容

arXiv:2610.19301v1 Announce Type: new
Abstract: Generative approaches to automatic International Classification of Diseases (ICD) coding use large language models (LLMs) to predict ICD codes from clinical documents. However, original ICD code strings are not ideal generation targets because the ICD hierarchy does not always reflect clinical relationships, and LLMs struggle to interpret and generate these codes. We introduce SemICD, a framework that trains LLMs to generate Semantic IDs (SIDs) instead. SemICD constructs SIDs by hierarchically clustering embeddings of textual code profiles, allowing semantically related codes to share prefixes while each complete SID uniquely identifies one ICD code. To align the SID tokens with clinical semantics, we employ two auxiliary tasks for bidirectional generation between textual code profiles and SIDs. Experiments on MIMIC-III and MIMIC-IV with four LLMs show that SemICD outperforms direct code generation, improving Micro-F1 by 1.34-8.00 points. Our code is available at https://github.com/youwillbethebest/SemICD.
