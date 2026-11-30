---
title: "MedGuideX: Internalizing Decision Logic from Executable Guidelines into Large Language Models for Clinical Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.26567"
tags: ["MedGuideX", "临床指南", "反事实问答"]
---

# MedGuideX: Internalizing Decision Logic from Executable Guidelines into Large Language Models for Clinical Reasoning

将临床指南推荐转化为可执行决策逻辑并生成事实/反事实问答数据训练医疗LLM，四项临床推理基准平均准确率相对提升10.42%。

[阅读原文](https://arxiv.org/abs/2605.26567)

## 内容

arXiv:2605.26567v2 Announce Type: replace
Abstract: Clinical practice guidelines (CPGs) encode evidence-based decision logic that clinicians apply by evaluating patient variables, conditional criteria, and recommendation rules. However, existing methods often use CPGs as free-text training data or retrieval sources, underutilizing their procedural decision structure. To better exploit this structure, we introduce a guideline-derived training pipeline that transforms CPG recommendations into executable clinical decision logic and uses it to generate factual and counterfactual question-answering data. These data teach models both guideline-supported decisions and how decisions change under different patient conditions. Post-training a medical LLM on the generated data yields MedGuideX. Across four clinical reasoning benchmarks, MedGuideX achieves a 10.42% relative improvement in average accuracy. Physician evaluation further shows that MedGuideX better recovers clinician-authored reasoning steps and produces physician-preferred rationales in faithfulness, validity, completeness, and conciseness. Overall, our results show that executable decision logic from CPGs can be transformed into scalable supervision for building reliable medical LLMs.
