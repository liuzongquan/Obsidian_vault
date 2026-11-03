---
title: "RubricWorld: World Model-Guided Rubric Optimization for LLM Graders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01986"
tags: ["RubricWorld", "评分量规", "LLM评分"]
---

# RubricWorld: World Model-Guided Rubric Optimization for LLM Graders

提出RubricWorld，用世界模型预测评分量规修改的纠错与退化率，在ASAP2.0将gpt-5-mini准确率从18.20%提至46.70%。

[阅读原文](https://arxiv.org/abs/2611.01986)

## 内容

arXiv:2611.01986v1 Announce Type: new
Abstract: Rubric optimization improves LLM grading by revising scoring instructions while keeping the grader's parameters fixed. Existing optimizers often judge edits by aggregate validation performance, limiting the supervision they retain about which errors an edit corrects or introduces. Testing each candidate also requires rescoring validation answers, which limits how many edits can be explored within a fixed budget. We propose RubricWorld, a framework that learns from previous edit evaluations to guide further search. Its world model predicts an edit's correction and degradation rates at score boundaries, conditioned on the current rubric state. The training signal comes from paired grading results: scores for the same answers before and after an edit. Predictions select one candidate for direct evaluation, and held-out confidence bounds determine whether it corrects enough target errors while keeping new errors within prespecified limits. Measured effects update the model even when the edit is rejected. Across EIR (National), ASAP2.0, and ASAP-SAS with three frozen LLM graders, RubricWorld achieves the highest score in 20 of 27 metric comparisons. On ASAP2.0, it raises gpt-5-mini accuracy from 18.20% with the original rubric to 46.70%, exceeding the strongest baseline, APO, by 22.60 percentage points. code will be released upon acceptance.
