---
title: "CogLLM: Predicting Human Reading Behavior Across Studies with Group-Level Reliability Ceilings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00486"
tags: ["CogLLM", "阅读行为预测", "可靠性上限"]
---

# CogLLM: Predicting Human Reading Behavior Across Studies with Group-Level Reliability Ceilings

训练CogLLM预测24项来源62种阅读行为指标，加入学习投影后12项高一致指标平均皮尔逊相关从0.510升至0.726。

[阅读原文](https://arxiv.org/abs/2612.00486)

## 内容

arXiv:2612.00486v1 Announce Type: new
Abstract: Reading studies measure responses such as marking hard words, slowing down and reporting contradictions. We train CogLLM to predict group responses on 62 measures from 24 sources, preserving each response format and the text readers could see when they responded. To interpret each score, we estimate how closely average responses to the same material would agree across groups of readers. In matched comparisons on the development split, adding CogLLM's learned projection to lexical and surprisal predictors raised mean Pearson correlation from 0.510 to 0.726 across 12 high-agreement measures. On 13 high-agreement measures, CogLLM reached an average of 75% of the estimated attainable Pearson correlation. Two keypress readback measures correlated at 0.856-0.961 overall and at -0.020 to 0.071 on differences between matched text versions. In an independent sentence-reading study, the error advantage over predicting zero interaction between the text edits was uncertain.
