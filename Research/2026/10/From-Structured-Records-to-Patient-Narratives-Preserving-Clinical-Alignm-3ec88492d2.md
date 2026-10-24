---
title: "From Structured Records to Patient Narratives: Preserving Clinical Alignment in LLM-Generated Health Summaries"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31467"
tags: ["RAG", "临床对齐", "健康摘要"]
---

# From Structured Records to Patient Narratives: Preserving Clinical Alignment in LLM-Generated Health Summaries

用约束生成与RAG将结构化生理记录转为患者叙事，4500条摘要显示接地约束提升临床对齐但增加阅读难度。

[阅读原文](https://arxiv.org/abs/2610.31467)

## 内容

arXiv:2610.31467v1 Announce Type: new
Abstract: As wearable and digital health systems increasingly generate longitudinal physiological records, communicating these observations in patient-accessible language remains a significant challenge. Large Language Models (LLMs) offer a promising mechanism for translating structured clinical information into readable narratives, but this process may introduce semantic drift, where clinically precise meaning is distorted during simplification. We investigate evidence-grounded health summarization for menstrual health monitoring using a constrained generation framework that combines structured evidence conditioning with Retrieval-Augmented Generation (RAG) using a prompt-based constrained generation framework. We evaluate semantic alignment using Natural Language Inference (NLI), atomic factuality metrics, and readability measures. Across three LLMs and 4,500 generated summaries, explicit grounding constraints consistently improve clinical alignment, particularly by improving uncertainty preservation and, once faithfulness is evaluated against retrieved evidence, generally preserving or improving faithfulness, while effects on omission remain model-dependent. We also find that improved clinical alignment comes at the cost of increased reading difficulty and medical terminology. These findings highlight the need to jointly evaluate faithfulness, uncertainty preservation, and readability when developing patient-facing medical LLM systems.
