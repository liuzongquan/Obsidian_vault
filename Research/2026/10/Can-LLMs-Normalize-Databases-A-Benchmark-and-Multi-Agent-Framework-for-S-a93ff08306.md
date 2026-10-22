---
title: "Can LLMs Normalize Databases? A Benchmark and Multi-Agent Framework for Schema Normalization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.11141"
tags: ["DNBENCH", "数据库范式化", "多智能体"]
---

# Can LLMs Normalize Databases? A Benchmark and Multi-Agent Framework for Schema Normalization

发布DNBENCH基准评测LLM数据库范式化能力，并提出多智能体框架MARS使DNB-SCORE提升82%。

[阅读原文](https://arxiv.org/abs/2609.11141)

## 内容

arXiv:2609.11141v2 Announce Type: replace
Abstract: Large Language Models (LLMs) are increasingly used to generate structured outputs, but their reliability remains unclear when those outputs must satisfy database-level constraints. We study this issue through database normalization, involving reasoning about functional dependencies, lossless join decompositions, and inter-table constraints. We introduce a Database Normalization Benchmark (DNBENCH), comprising 3,275 samples for evaluating LLM-driven database normalization from 1NF to BCNF. DNBENCH uses a three-axis protocol to measure semantic equivalence, structural accuracy, and logical validity. Across Single, Complex, and Real World levels, DNBENCH uncovers recurring failures in dependency inference, schema decomposition, and inter-table constraint reconstruction. We further propose Multi-Agent Reasoning for Schemas (MARS), which separates evidence extraction, violation diagnosis, and decomposition planning from schema generation and verification. MARS improves the DNB-SCORE by 82.0% over the single-prompt baseline. All artifacts will be released upon acceptance.
