---
title: "Enhancing LLM Medical Coding with Structured External Knowledge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.27377"
tags: ["RAG-Coding", "医疗编码", "ICD知识图谱"]
---

# Enhancing LLM Medical Coding with Structured External Knowledge

提出免训练的智能体RAG-Coding，将ICD表格编码为知识图谱，在MDACE上micro-F1超最强基线3-13%。

[阅读原文](https://arxiv.org/abs/2605.27377)

## 内容

arXiv:2605.27377v3 Announce Type: replace-cross
Abstract: Accurate medical coding requires consulting authoritative resources such as the ICD tabular list and coding guidelines. Existing LLM-based automated methods largely rely on internal model knowledge, which is prone to hallucination and cannot keep pace with guideline updates. We introduce RAG-Coding, an agentic, training-free method that augments LLMs with structured external knowledge. Specifically, we encode the tabular list as a knowledge graph capturing hierarchical and instructional code relationships, and distil the guidelines into concise, code-specific summaries rather than retrieving raw text. On the MDACE dataset, RAG-Coding outperforms the strongest LLM-based baseline by 3--13\% in micro-F1 and 1--8\% in macro-F1 across five LLM backbones; compared to the supervised state-of-the-art, PLM-ICD, RAG-Coding achieves 11\% higher recall at the cost of 6\% lower precision. We also release MDACE-2025, an expert re-annotation of the MDACE test set under the contemporary 2025 ICD-10-CM/PCS guidelines. On MDACE-2025, RAG-Coding also outperforms all baselines notably in micro- and macro-F1, demonstrating effective generalisation to guideline updates. Ablation studies show stepwise gains, confirming the value of structured external knowledge for LLM-based medical coding.
