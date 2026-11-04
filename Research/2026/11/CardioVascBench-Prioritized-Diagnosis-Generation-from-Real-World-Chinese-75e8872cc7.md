---
title: "CardioVascBench:Prioritized Diagnosis Generation from Real-World Chinese Cardiovascular Records"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04687"
tags: ["CardioVascBench", "心血管诊断", "知识增强Agent"]
---

# CardioVascBench:Prioritized Diagnosis Generation from Real-World Chinese Cardiovascular Records

发布3262例中国心血管住院记录的分级诊断生成基准，监督微调加知识增强Agent综合分比单独微调高73.5%。

[阅读原文](https://arxiv.org/abs/2611.04687)

## 内容

arXiv:2611.04687v1 Announce Type: new
Abstract: Identifying the primary diagnosis alone does not fully characterize a model's diagnosis-generation performance. We introduce CardioVascBench, a retrospective benchmark for prioritized diagnosis generation from real-world Chinese cardiovascular inpatient records. It contains 3,262 de-identified cases, with 2,174 for training and 1,088 for evaluation, linking clinical narratives and textual ECG reports to expert-verified, ordered discharge diagnoses standardized to ICD-10. An English translation of the evaluation set supports aligned cross-lingual comparison. Our evaluation protocol combines terminology normalization and rank-aware scoring to separately assess primary-diagnosis identification, reference-diagnosis coverage, and list precision. Evaluation across 36 systems shows that higher primary-diagnosis accuracy does not necessarily imply higher list precision against discharge references. We also provide CardioKG-Agent, a knowledge-enhanced baseline combining entity normalization, constrained graph retrieval, and guideline evidence. In a staged comparison of three baseline models, supervised fine-tuning plus the agent achieves a 73.5% higher mean composite score than fine-tuning alone, representing a system-level gain. These results measure retrospective agreement with recorded diagnoses; agreement between metric rankings and physician judgments remains to be validated. CardioVascBench supports research on diagnosis prioritization and knowledge-enhanced generation.
