---
title: "ARMED: Adaptive Retrieval-Augmented Medication Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16440"
tags: ["ARMED", "临床RAG", "药物推荐"]
---

# ARMED: Adaptive Retrieval-Augmented Medication Recommendation

提出ARMED自适应临床RAG框架，动态扩展检索并过滤证据，在MIMIC-IV上提升药物推荐质量。

[阅读原文](https://arxiv.org/abs/2610.16440)

## 内容

arXiv:2610.16440v1 Announce Type: cross
Abstract: Medication recommendation requires jointly considering diagnoses, comorbidities, longitudinal patient history, and treatment interactions. Although recent retrieval-augmented generation approaches using language models have shown promise for clinical recommendation, most existing systems rely on fixed retrieval pipelines that cannot adapt to diverse clinical retrieval scenarios and may introduce noisy or irrelevant evidence. We propose ARMED, an adaptive clinical RAG framework that dynamically expands retrieval according to retrieval sufficiency and current-admission relevance. ARMED first observes the initial retrieval outcome and selectively performs supplementary or fallback multi-query retrieval when additional evidence is needed. The framework also incorporates a relevance gate that activates only clinically relevant same-patient history and organizes retrieved evidence into structured query-level clinical evidence. Experiments on MIMIC-IV demonstrate that ARMED consistently outperforms previous static retrieval baselines and improves overall medication recommendation quality. By combining locally runnable small language models with adaptive retrieval, ARMED supports medication recommendation without relying on external language model APIs or task-specific fine-tuning.
