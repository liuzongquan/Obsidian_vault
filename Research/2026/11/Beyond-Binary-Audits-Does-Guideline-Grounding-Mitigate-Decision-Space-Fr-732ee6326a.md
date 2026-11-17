---
title: "Beyond Binary Audits: Does Guideline Grounding Mitigate Decision-Space Framing in LLM Opioid Prescribing?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18631"
tags: ["阿片类处方", "Q-Pain++", "指南检索"]
---

# Beyond Binary Audits: Does Guideline Grounding Mitigate Decision-Space Framing in LLM Opioid Prescribing?

论文提出Q-Pain++压力测试，发现增加剂量选项会降低LLM与专家阿片类处方的一致性，指南检索仅部分缓解。

[阅读原文](https://arxiv.org/abs/2611.18631)

## 内容

arXiv:2611.18631v1 Announce Type: new
Abstract: Audits of LLMs for bias in opioid prescribing have largely relied on binary treatment decisions, a signal that current models have saturated. We introduce Q-Pain++, a full-factorial stress test that holds clinical content fixed while independently varying clinical risk factors and the granularity of the available dosage options. Adding an intermediate dosage option to otherwise unchanged vignettes substantially lowers agreement with expert-annotated dosages for most models, while demographic differences in dosage decisions remain small in all but one configuration once clinical risk factors are added. Grounding models in perioperative guidelines through retrieval reduces this framing effect on average but does not eliminate it, and one model's treatment decisions change when the retrieved passages are reordered. These results suggest that audits should vary the answer format, not only patient identity. We will release our codebase as well as Guideline-RAG-associated resources on GitHub (https://github.com/su-boussard-lab/llm-guideline-grounding-opioids).
