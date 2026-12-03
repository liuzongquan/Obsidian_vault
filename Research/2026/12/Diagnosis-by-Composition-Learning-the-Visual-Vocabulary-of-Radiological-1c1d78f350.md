---
title: "Diagnosis by Composition: Learning the Visual Vocabulary of Radiological Diagnosis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05231"
tags: ["DbC", "放射学发现", "可解释诊断"]
---

# Diagnosis by Composition: Learning the Visual Vocabulary of Radiological Diagnosis

提出Diagnosis by Composition框架，将诊断从疾病标签转为组合放射学发现，通过学习发现密集激活图并按指南规则组合，在多期肝脏CT上提升泛化与可解释性。

[阅读原文](https://arxiv.org/abs/2611.05231)

## 内容

arXiv:2611.05231v2 Announce Type: replace
Abstract: Mainstream CT diagnostic models are trained end-to-end to predict disease labels. However, a disease label is an abstract clinical conclusion rather than a direct visual entity. Instead, CT scans manifest radiological findings, which are observable lesion attributes such as density, margins, and enhancement patterns. Serving as the basis for both clinical guidelines and radiologists' reasoning, these findings constitute the true visual primitives of diagnosis. In this paper, we propose Diagnosis by Composition (DbC), a framework that shifts the learning paradigm from holistic diseases to compositional findings. DbC grounds each finding as a dense activation map aligned with its text embedding, and executes diagnosis by composing the guideline-specified finding maps via a parameter-free deterministic rule. By entirely eliminating disease labels from the training targets, DbC ensures that every prediction is intrinsically interpretable and auditable against clinical definitions. Extensive experiments on multi-phase liver CT demonstrate that DbC learns a more accurate and much more generalizable representation. Under full supervision, DbC outperforms competing methods and exhibits superior data efficiency across all training scales compared to a matched model trained directly on diseases. It further significantly outperforms competing methods in both detection and localization across unseen diseases, rare cross-institutional diseases, and external cohorts. Controlled ablations confirm that these gains stem from learning findings rather than diseases. Overall, DbC shows that learning what is visible and composing what is concluded yields a diagnostic model that is generalizable across diseases and institutions, adaptable to new diseases without retraining, and interpretable and auditable by design.
