---
title: "TRU-PULSE: Population Understanding through Longitudinal Synthesis of Evidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36310"
tags: ["TRU-PULSE", "纵向病历", "临床推理"]
---

# TRU-PULSE: Population Understanding through Longitudinal Synthesis of Evidence

论文提出TRU-PULSE分搜索与研究两阶段处理纵向病历，答案带笔记级引用并标注证据不足，专家核验患者精度1.00、笔记精度0.97。

[阅读原文](https://arxiv.org/abs/2611.36310)

## 内容

arXiv:2611.36310v1 Announce Type: new
Abstract: Real-world clinical data is longitudinal. Over many visits, patients build long histories of notes, diagnoses, and treatments that together form a patient journey. These journeys enable investigation of longitudinal clinical questions that link earlier conditions, exposures, or interventions to later outcomes. Answering such questions is difficult because relevant evidence is distributed across temporally distant phases of a patient's journey, and no single note contains it. We present TRU-PULSE, an agentic system for extracting insights grounded in real clinical journeys. TRU-PULSE divides the task into Search and Research. Search maps a natural-language question to clinical concepts, finds relevant parts of each patient's journey, and combines them into patient-level evidence. Research then reasons over this evidence, synthesizes findings with note-level citations, and assesses whether the evidence is sufficient. We evaluate TRU-PULSE on a large proprietary real-world clinical records and a synthetic dataset. Our results show hybrid ranking over patient-level summaries is the most effective search strategy. Research produces findings grounded in cited source notes and flags questions with insufficient evidence. Clinical experts verify 1.00 patient precision and 0.97 note precision. On 17 questions run over real clinical data, all answer-relevance and clinical-accuracy ratings are 5/5.
