---
title: "Towards end-to-end LLM-based censoring-aware survival analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25399"
tags: ["LLMSurvival", "生存分析", "删失数据"]
---

# Towards end-to-end LLM-based censoring-aware survival analysis

提出LLMSurvival将删失生存分析转为成对排序，在ICU死亡和骨折预测上优于Cox和深度模型。

[阅读原文](https://arxiv.org/abs/2605.25399)

## 内容

arXiv:2605.25399v2 Announce Type: replace
Abstract: Objective: Survival analysis is central to medical prediction, yet large language models (LLMs) are rarely used as end-to-end survival models because censoring prevents straightforward supervised fine-tuning. Here we present LLMSurvival, a framework that enables censoring-aware survival analysis with unmodified LLMs operating directly on tabular clinical data.
Materials and Methods: LLMSurvival reformulates time-to-event prediction as pairwise ranking among comparable subjects, and derives test-time risk by aggregating comparisons against anchor individuals from the training cohort.
Results: Across two clinical tasks (ICU mortality prediction in MIMIC-IV and fragility fracture prediction in a NewYork-Presbyterian/Weill Cornell Medicine cohort), LLMSurvival improves overall concordance over Cox proportional hazards modeling by 3.1% for ICU mortality and 0.5% for fracture risk, 2.1% on average for ICU mortality and 2.8% for fracture risk over three established deep learning survival models.
Discussion: The results show that survival modeling with censoring can be made compatible with LLM fine-tuning through comparison-based reformulation. The framework demonstrates high portability and superior performance over expert curated scores like SAPS-II and FRAX scores across diverse clinical context. Furthermore, the framework supports local deployment, as compact, publicly available base models provide sufficient performance.
Conclusion: The LLMSurvival framework serves as a proof of concept for an integrated, censoring-conscious approach to survival analysis via LLMs.
