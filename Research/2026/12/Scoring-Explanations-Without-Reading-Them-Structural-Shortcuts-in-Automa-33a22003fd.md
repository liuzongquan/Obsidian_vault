---
title: "Scoring Explanations Without Reading Them: Structural Shortcuts in Automated-Interpretability Evaluation Data"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37676"
tags: ["可解释性评测", "结构捷径", "Neuronpedia"]
---

# Scoring Explanations Without Reading Them: Structural Shortcuts in Automated-Interpretability Evaluation Data

用只读取构造信息的规则给自动可解释性打分，Neuronpedia等公开流程上平衡准确率达0.969，高于存储的LLM评分器。

[阅读原文](https://arxiv.org/abs/2610.37676)

## 内容

arXiv:2610.37676v2 Announce Type: replace
Abstract: Can an automated-interpretability score be earned without reading the explanation it judges? Earlier checks varied explainers, models or settings, not item construction. We score four public pipelines with rules reading only this construction. On Neuronpedia's stored fuzzing runs, a seed-free rule that counts marked tokens, told the negatives' mark count (which the constructor computes from the positives' activations), reaches balanced accuracy 0.969, against 0.838 for stored LLM scorers; reading only a run's unlabeled marks, a post hoc rule reaches 0.905 on GPT-2 and, frozen, reaches 0.902 against 0.844 on 500 held-out features in a preregistered test; it is not resolved on 27 Gemma runs. The pinned scorer fork, run on all 2,030 stored runs, gives our rebuilt marks on every item and reproduces each run's stored item order; on these marks a centre-token rule reaches 0.979. Current delphi and OpenAI's simulation sets carry similar cues. Jev, a typed decision model, scores higher on stored snippets than on natural windows for 44 of 49 features; a preregistered test does not show the cue reordering features. On natural windows cut at random offsets, Jev's mean pooled correlation is 0.331 with the real explanation and 0.013 with shuffled ones; an open 8B simulator also reads it. Removing the mark cues moves neither the stored llama scorer's level nor the one published dictionary gap we could rescore. Score levels here say little about the explanation, though published orderings are not shown to be wrong. Papers that compare dictionaries or explainers should report each score beside the best explanation-free rule on the same items.
