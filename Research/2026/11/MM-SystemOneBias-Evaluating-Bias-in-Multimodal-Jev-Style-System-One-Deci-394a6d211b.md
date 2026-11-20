---
title: "MM-SystemOneBias: Evaluating Bias in Multimodal Jev-Style System One Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26557"
tags: ["决策偏见", "多模态", "配对干预"]
---

# MM-SystemOneBias: Evaluating Bias in Multimodal Jev-Style System One Decision Models

提出MM-SystemOneBias基准，用六类配对干预评估多模态单遍决策模型及其骨干的偏见稳定性。

[阅读原文](https://arxiv.org/abs/2611.26557)

## 内容

arXiv:2611.26557v1 Announce Type: new
Abstract: When multimodal decision models determine actions, moderation outcomes, or quality judgments, their reliability depends on preserving semantic decisions across presentation changes, ignoring irrelevant additions, and distinguishing information consistent with task evidence from information that conflicts with it. Existing evaluations study decision-interface biases and multimodal model behavior in separate settings, leaving no common protocol to compare multimodal decision models with their backbones on practical tasks. We introduce \textbf{MM-SystemOneBias}, which evaluates 13 models on 5,323 original instances from nine public datasets and 11 task scenarios using six paired interventions: option order, option label, external judgment, image--text description, irrelevant information, and rating scale. Across seven matched decision-model--backbone pairs, decision models are more stable under option-label, irrelevant-information, and rating-scale changes in all seven pairs; six pairs also show lower option-order flip rates. They incur smaller accuracy losses under incorrect external judgments in all seven pairs and conflicting descriptions in six. In six pairs, they gain less accuracy from correct external judgments and show less favorable accuracy changes under consistent descriptions. Among pairs with unchanged semantic decisions, mean absolute changes in answer probabilities range from 4.56 to 11.55 percentage points, revealing input effects that accuracy alone misses.
