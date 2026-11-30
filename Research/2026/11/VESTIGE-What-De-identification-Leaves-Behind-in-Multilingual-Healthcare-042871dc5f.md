---
title: "VESTIGE: What De-identification Leaves Behind in Multilingual Healthcare Communication"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37235"
tags: ["VESTIGE", "去标识化", "医疗文本"]
---

# VESTIGE: What De-identification Leaves Behind in Multilingual Healthcare Communication

发布VESTIGE，含508篇德法英合成医疗文本的去标识化基准，标注直接与间接标识符并给出监管风险画像。

[阅读原文](https://arxiv.org/abs/2611.37235)

## 内容

arXiv:2611.37235v1 Announce Type: cross
Abstract: We present VESTIGE, a multilingual benchmark for evaluating automated de-identification and auditing re-identification risk in healthcare-related free text. The dataset comprises 508 synthetic documents in German, French, and English across eight clinically relevant genres in ambulatory care (e.g., medical dictation, consultation-assistant dialogue), generated via a two-stage LLM pipeline: a structured blueprint of the document content is sampled, then rendered into natural language under genre- and language-specific style constraints. All documents are annotated with direct (PII) and indirect (IPI) identifier spans (IAA with alpha = 0.91 and alpha = 0.58, respectively), and each identifier type is assigned a multi-dimensional re-identification risk profile grounded in GDPR and HIPAA. We report baseline de-identification performance of F1 = 0.72 and present a prototype tool that links missed identifiers to their risk profiles to support manual inspection of residual risk. The benchmark thus combines three European languages, eight healthcare genres, and a fine-grained, regulation-grounded risk taxonomy for every identifier type. Data, models and code are open-source and can be found on Hugging Face and GitHub.
