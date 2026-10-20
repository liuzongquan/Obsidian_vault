---
title: "Rubrics Carry the Standard: Shapley Attribution for Checklist-Based LLM Judges"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24971"
tags: ["Shapley值", "Rubric评审", "LLM评判"]
---

# Rubrics Carry the Standard: Shapley Attribution for Checklist-Based LLM Judges

发现评分规则内容比评审模型更能决定通过率（2%-100%），并给出全通过聚合下各项检查Shapley值的闭式解。

[阅读原文](https://arxiv.org/abs/2610.24971)

## 内容

arXiv:2610.24971v1 Announce Type: new
Abstract: Checklist rubrics applied by large language model (LLM) judges have become a standard instrument for evaluating open-ended outputs and for rewarding them during training. Two assumptions surround this practice: that leniency or strictness is a property of the judge model, and that a rubric can be improved by asking a model to review it. We test both in a controlled grading task with planted flaws and on two human-labeled datasets, SummEdits and RAGTruth. Holding the judge and the outputs fixed, rubric content moves the pass rate of correct outputs from 2% to 100%, whereas changing the judge model or the rendering of the same checks moves it by a few points. Model self-review then drifts the rubric toward the reviser's own standard: it adds requirements the task never stated and deletes checks that human labels had taught, with three reviser models and on all three datasets. To measure and control this, we show that under all-must-pass aggregation the Shapley value of each check has an exact closed form, which yields per-check catch credit, false-fail blame and unique catches in linear time. Attribution shows that self-review deletes the checks that do unique work and keeps the checks that cause false fails. A change-control gate that combines these quantities with a provenance freeze on label-derived checks holds nearly every drifting revision chain at its starting quality, with identical decisions under three judge models.
