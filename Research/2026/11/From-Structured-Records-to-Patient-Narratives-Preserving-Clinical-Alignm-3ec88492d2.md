---
title: "From Structured Records to Patient Narratives: Preserving Clinical Alignment in LLM-Generated Health Summaries"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.31467"
tags: ["健康摘要", "语义一致性", "RAG"]
---

# From Structured Records to Patient Narratives: Preserving Clinical Alignment in LLM-Generated Health Summaries

研究LLM把结构化健康记录转为患者叙述时的语义漂移，接地约束提升一致性但增加阅读难度。

[阅读原文](https://arxiv.org/abs/2610.31467)

## 内容

arXiv:2610.31467v2 Announce Type: replace
Abstract: As wearable and digital health systems increasingly generate longitudinal physiological records, communicating these observations in patient-accessible language remains a significant challenge. Large Language Models (LLMs) offer a promising mechanism for translating structured clinical information into readable narratives, but this process may introduce semantic drift, where clinically precise meaning is distorted during simplification. We present a controlled study of semantic consistency between semi-synthetic menstrual-health records and the patient-facing summaries LLMs generate from them. Evidence-grounding constraints are expressed as prompt instructions and optionally combined with lay-term definitions retrieved via Retrieval-Augmented Generation (RAG). We evaluate alignment with the source record using automatic evaluation metrics based on Natural Language Inference (NLI) and atomic factuality, alongside readability measures. Across three LLMs and 4,500 generated summaries, explicit grounding constraints consistently improve alignment with the source record, particularly uncertainty preservation; faithfulness, evaluated against the record and the retrieved definitions, is generally preserved or improved, while effects on omission remain model-dependent. Improved alignment comes at the cost of increased reading difficulty and more technical language. As the records are semi-synthetic and the metrics are not yet validated against expert judgment, these findings characterize semantic consistency rather than clinical validity. They highlight the need to jointly evaluate faithfulness, uncertainty preservation, and readability when developing patient-facing medical LLM systems.
