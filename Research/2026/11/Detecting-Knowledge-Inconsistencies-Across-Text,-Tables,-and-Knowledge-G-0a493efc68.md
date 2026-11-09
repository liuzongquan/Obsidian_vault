---
title: "Detecting Knowledge Inconsistencies Across Text, Tables, and Knowledge Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.25959"
tags: ["Kontrast", "知识不一致", "Wikidata"]
---

# Detecting Knowledge Inconsistencies Across Text, Tables, and Knowledge Graphs

提出Kontrast框架，用Text-to-SPARQL与LLM推理比较表格答案与知识图谱证据，检测并分类跨模态知识冲突。

[阅读原文](https://arxiv.org/abs/2607.25959)

## 内容

arXiv:2607.25959v3 Announce Type: replace-cross
Abstract: Wikipedia and Wikidata are widely used for information access, LLM pre-training, and retrieval-augmented generation. Their knowledge is deeply connected but scattered across text, tables, and knowledge graphs. This raises a practical question: when these modalities disagree, how can we detect and explain the conflict? We study this problem as modality-level inconsistency detection. We first introduce a taxonomy of cross-modal knowledge inconsistencies, covering information granularity differences, direct conflicts, temporal changes, and KG incompleteness. We then present Kontrast, an automatic framework that uses Text-to-SPARQL and LLM reasoning to compare table-based answers with KG evidence and categorize the resulting inconsistencies. Experiments on various Table-QA datasets show that cross-modal inconsistencies are common and informative. They reveal not only true knowledge conflicts, but also missing KG structure and temporal mismatches while being limited by Text-to-SPARQL errors and noise. Our analysis shows that text, tables, and KGs can complement and correct one another through systematic comparison. Kontrast provides a practical tool for large-scale knowledge auditing and establishes a benchmark for future work on cross-modal knowledge consistency. Code and data are available at https://github.com/ECLADATTA/KONTRAST.
