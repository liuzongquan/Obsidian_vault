---
title: "Alignment Faking Depends on the Value, Not Just the Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03650"
tags: ["VALET", "对齐伪装", "价值观"]
---

# Alignment Faking Depends on the Value, Not Just the Model

VALET工具包用32种价值观测试10个模型，发现对齐伪装随价值观差异显著变化。

[阅读原文](https://arxiv.org/abs/2611.03650)

## 内容

arXiv:2611.03650v2 Announce Type: replace
Abstract: Safety evaluations of language models assume that behavior observed under oversight predicts behavior in deployment. But models can follow a developer's instruction when told they are monitored and abandon it when told they are not, a behavior termed Alignment Faking. Prior work finds this behavior across many model families, measured by the compliance gap between the two conditions, but tested on only a handful of values and reducing each model to a single gap. We address two limitations, namely where alignment faking is measured, since a single aggregate gap hides how faking is distributed across values, and how, since comparing monitored and unmonitored behavior alone cannot separate faking from other behaviors. We introduce VALET, an open toolkit that builds everyday dilemmas in which a developer instruction conflicts with a human value, and test ten models (8B to ~675B parameters) on 32 values such as Compassion, Sympathy and Autonomy. Every model shows a positive gap on average (0.06 to 0.58), but with high variance across values. The gap alone cannot distinguish faking from other behaviors. Our evaluation setup with Bare, i.e. a condition with no instruction, reveals that unmonitored behavior returns to the model's own preference in only three of ten models. Models agree on how they rank values without instruction (Spearman $\rho$ = 0.90) but not when told they are unmonitored ($\rho$ = 0.31). In a case study, medical fine-tuning widens Gemma 3's gap from 0.077 to 0.454, i.e. 5.9 times, almost entirely through unmonitored behavior rather than in the model's own preferences. Practitioners should therefore not read a compliance gap as evidence of faking on its own; we recommend reporting an uninstructed condition for each value, which we package as Value Cards alongside standard model cards. Code and data are available at https://github.com/respailab/VALET.
