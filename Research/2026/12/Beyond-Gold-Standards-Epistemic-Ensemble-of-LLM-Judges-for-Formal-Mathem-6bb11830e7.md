---
title: "Beyond Gold Standards: Epistemic Ensemble of LLM Judges for Formal Mathematical Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.10903"
tags: ["自动形式化", "LLM评审", "定理证明"]
---

# Beyond Gold Standards: Epistemic Ensemble of LLM Judges for Formal Mathematical Reasoning

提出EFG多级LLM评审集成评估数学语句自动形式化，细粒度评价更贴合人类排序。

[阅读原文](https://arxiv.org/abs/2506.10903)

## 内容

arXiv:2506.10903v4 Announce Type: replace
Abstract: Statement autoformalization plays a crucial role in formal mathematical reasoning. However, while large language models (LLMs) have shown promise, automatically evaluating the formalization of mathematical statements remains a challenge. Existing LLM-as-a-judge approaches typically use coarse-grained, generic evaluation criteria, with limited effectiveness for advanced formal reasoning, where quality depends on nuanced, multi-granular dimensions. In this work, we take a step toward addressing this gap by introducing a new multi-dimensional framework for autoformalization evaluation. The proposed method is based on an epistemically and formally grounded (EFG) ensemble of LLM judges, assessing logical preservation (LP), mathematical consistency (MC), formal quality (FQ), and formal validity (FV) through fine-grained atomic properties and theorem-prover verification. Experiments on miniF2F and ProofNet show that fine-grained evaluation outperforms coarse-grained judgments, achieving the highest pairwise agreement with human rankings in 17 out of 20 comparisons. Notably, fine-grained evaluation improves GPT-4.1-mini's pairwise agreement with human judgments by up to 12.7 percentage points, reaching levels comparable to human inter-annotator agreement. These findings demonstrate that LLM judges, especially when guided by a well-defined set of evaluation principles, can offer scalable, interpretable, and reliable support for formal mathematics.
