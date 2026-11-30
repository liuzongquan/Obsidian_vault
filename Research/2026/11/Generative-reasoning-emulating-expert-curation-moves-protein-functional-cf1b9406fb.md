---
title: "Generative reasoning emulating expert curation moves protein functional annotation beyond pattern matching at scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35048"
tags: ["SeqStudio", "蛋白注释", "生成推理"]
---

# Generative reasoning emulating expert curation moves protein functional annotation beyond pattern matching at scale

提出SeqStudio，用LLM整合多源证据做蛋白功能注释，20百万蛋白注释一致性超91%。

[阅读原文](https://arxiv.org/abs/2611.35048)

## 内容

arXiv:2611.35048v1 Announce Type: cross
Abstract: Protein functional annotation remains a bottleneck despite rapid advances in genomic sequencing and structure prediction. Expert curators integrate heterogeneous computational evidence and resolve biological conflicts, whereas automated pattern-matching tools often yield fragmented labels lacking mechanistic context. We ask whether this integrative reasoning can be emulated computationally at scale. We introduce SeqStudio, a generative system that integrates sequence homology, domain architecture, three-dimensional structural similarity, and membrane topology within a large language model reasoning framework. Benchmarked against expert-curated Swiss-Prot records, SeqStudio achieves over 91% annotation consistency, with performance maintained on a temporal benchmark of 1,057 Swiss-Prot entries first released in 2025. Applied to over 20 million UniProtKB proteins, most with minimal or absent functional characterization, SeqStudio increases median annotation completeness from 1-3 to 5-6 functional fields per protein and produces coherent mechanistic explanations. Confidence-based quality auditing yields estimated expert annotation cost reductions of 99.6% and a greater than 2,300-fold speedup relative to manual curation. Case studies illustrate evidence weighting by functional relevance, reconstruction of multi-domain functional logic, and detection of remote homologs missed by sequence-based search. These results support evidence-grounded generative reasoning as a scalable approach to extending expert protein annotation and characterizing the unannotated proteome.
