---
title: "MM-SystemOneBias: Evaluating Bias in Multimodal Jev-Style System One Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26557"
tags: ["多模态偏差", "决策模型", "外部干预"]
---

# MM-SystemOneBias: Evaluating Bias in Multimodal Jev-Style System One Decision Models

提出MM-SystemOneBias，评测决策模型在6类干预下的多模态偏差，外部错误判断致20.14%答错。

[阅读原文](https://arxiv.org/abs/2611.26557)

## 内容

arXiv:2611.26557v2 Announce Type: replace
Abstract: Reliable multimodal decision models must preserve semantic decisions across presentation changes, ignore irrelevant additions, and distinguish supporting from conflicting text, yet existing studies examine decision-interface biases and multimodal behavior separately without matched backbone comparisons. We introduce \textbf{MM-SystemOneBias}, evaluating 8 decision models and 5 backbones on 5,323 original instances across 9 datasets, 11 task scenarios, and 6 interventions: option order, option label, external judgment, image--text description, irrelevant information, and rating scale. Decision models remain sensitive across interventions: incorrect external judgments introduce errors in 20.14\% of originally correct responses on average, conflicting descriptions redirect decisions even when rejected in isolation, and answer probabilities on unchanged decisions show mean absolute shifts of 2.92\% to 8.97\%. Relative to backbones, decision models improve presentation, rating-scale, and irrelevant-information stability, yet face a trade-off on added text: they lose less accuracy to misleading cues while gaining less from correct judgments and often losing accuracy under consistent descriptions. These findings highlight visual grounding and probability robustness as key priorities.The code and dataset is available at https://github.com/ALIENS32/MM-SystemOneBias
