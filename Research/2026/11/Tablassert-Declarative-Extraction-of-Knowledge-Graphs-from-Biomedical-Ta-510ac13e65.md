---
title: "Tablassert: Declarative Extraction of Knowledge Graphs from Biomedical Tables"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31614"
tags: ["Tablassert", "知识图谱", "生物医学表格"]
---

# Tablassert: Declarative Extraction of Knowledge Graphs from Biomedical Tables

提出Tablassert用YAML声明式抽取生物医学表格知识图谱，并对接Translator标准。

[阅读原文](https://arxiv.org/abs/2611.31614)

## 内容

arXiv:2611.31614v1 Announce Type: new
Abstract: Tables published in biomedical research papers, particularly supplemental tables, capture knowledge assertions that may not be in the main text of the manuscript for several reasons, including low statistical significance, space limitations, and narrative scope. These tables include data (e.g., association statistics, assay readouts, curated gene lists, and omics) encoding relationships between biological entities. Tablassert converts such tabular data (Excel, CSV, TSV, Parquet) into knowledge graphs ready for the NCATS Biomedical Data Translator (Fecho et al. 2025). A user declares in YAML how each table's data map to subject-predicate-object-qualifier statements; Tablassert resolves free text (e.g., ''lung cancer'') to standard identifiers, attaches provenance and statistics, and emits graph files conforming to Translator standards (D. Unni, Bruskiewich, and Moxon 2026; D. R. Unni et al. 2022).
