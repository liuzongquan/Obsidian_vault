---
title: "LLMs Probe, Experts Decide: Disagreement-Guided Taxonomy Refinement"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02935"
tags: ["DGTR", "分类体系", "标注分歧"]
---

# LLMs Probe, Experts Decide: Disagreement-Guided Taxonomy Refinement

提出分歧引导的分类体系修订方法，将LLM反复分歧作为诊断证据，五模型Fleiss kappa从0.52升至0.72。

[阅读原文](https://arxiv.org/abs/2612.02935)

## 内容

arXiv:2612.02935v1 Announce Type: new
Abstract: Annotator disagreement is usually treated as noise, even though its recurrence can signal defects in the annotation taxonomy itself. Finding and repairing such defects is labor-intensive, because each revision cycle traditionally requires a new round of human annotation. The present study introduces Disagreement-Guided Taxonomy Refinement (DGTR), an expert-led method that treats recurrent disagreement among large language models (LLMs) as diagnostic evidence for revising the taxonomy. Multiple LLMs independently annotate the same data, recurrent disagreements are diagnosed, and experts revise the taxonomy and record each revision's expected effect before re-annotation. The method was tested in a controlled retrospective case study, in which five LLMs labeled the same learner edits under three existing versions of a Chinese learner grammatical error taxonomy. Agreement among the five models rose from Fleiss' $\kappa$ = 0.52 to 0.72 on the development set, and the increase held on the test set. In a blind check of the final version, two experts agreed on the major label layers, and model labels largely agreed with their consensus. The findings suggest that LLM disagreement offers scalable, systematic evidence for taxonomy development, with experts deciding which distinctions are worth keeping.
