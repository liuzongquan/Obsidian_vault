---
title: "Natural Language Processing for Aligning Readings with Learning Objectives and Assessing Topic Balance in Dental Education"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15941"
tags: ["牙科教育", "阅读清单", "NLI"]
---

# Natural Language Processing for Aligning Readings with Learning Objectives and Assessing Topic Balance in Dental Education

提出NLP流程评估牙科教育阅读材料与学习目标匹配度，结合余弦与NLI达0.73准确率。

[阅读原文](https://arxiv.org/abs/2610.15941)

## 内容

arXiv:2610.15941v1 Announce Type: new
Abstract: Curriculum teams often lack time to check whether assigned readings support learning objectives (LOs) and whether topic coverage is balanced. We present a natural language processing (NLP) workflow to support evidence-informed curation of reading lists. The workflow combines PubMedBERT sentence embeddings and cosine similarity for retrieval, natural language inference (NLI) for evidence checking, and topic modeling for coverage analysis. We tested the approach in dental education using 13 course-level LOs and a PubMed-derived corpus of 3,837 LO-abstract pairs. Median cosine similarity ranged from 0.86 to 0.91 across the 13 LOs, showing generally high semantic similarity. Topic modeling showed broad but uneven coverage, with one or two dominant topics per domain. Similarity alone was not enough for selecting readings: among high-similarity pairs (cosine 0.90-1.00), 22.9% were classified by NLI as neutral or contradictory. In a 49-pair expert-labeled validation set, cosine-based retrieval (cosine >= 0.90) achieved 0.69 accuracy, while the combined cosine and NLI approach achieved 0.73 accuracy against expert alignment labels. Overall, the workflow shows how AI can support curriculum alignment by reducing false positives and helping select readings that better match intended LOs.
