---
title: "Spontaneous reasoning reorders language models' gains from chain-of-thought"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37660"
tags: ["思维链", "推理增益", "强制回答"]
---

# Spontaneous reasoning reorders language models' gains from chain-of-thought

指出直接答案基线常未阻止模型自行推理，改以强制短答为对照会改变CoT增益估计、模型强弱排序与少样本效果结论。

[阅读原文](https://arxiv.org/abs/2611.37660)

## 内容

arXiv:2611.37660v1 Announce Type: new
Abstract: Chain-of-thought prompting asks a language model to reason in writing before answering. Its benefit is measured against a direct answer, for which the model is asked for the answer alone. In 16 of 20 published comparisons, nothing stopped the model from writing out its reasoning anyway. Many models do: told to show no working, 29 open-weight models answered at length a third of the time. We compared this requested answer with a forced one, which we began for the model and cut short after a few words. The most accurate of 36 models, a commercial model with reasoning off, gained 2.7 points from chain-of-thought against its requested answers and 16.0 against its forced ones. Measuring gains against the forced answer instead of the requested one reversed which of two models gained more in about one pair in five, shrank the measured advantage of stronger models and reversed the measured effect of five-shot prompting in arithmetic. Flagship models no longer let reasoning be switched off, so their measured gains depend on how the direct answer is built.
