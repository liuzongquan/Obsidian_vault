---
title: "Easy to Solve, Hard to Break? Label-Free Prediction of Answer Robustness in Reasoning Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38628"
tags: ["答案鲁棒性", "难度探针", "推理模型"]
---

# Easy to Solve, Hard to Break? Label-Free Prediction of Answer Robustness in Reasoning Models

提出无标签难度探针预测推理模型答案鲁棒性，在34行小模型标注上正确28行。

[阅读原文](https://arxiv.org/abs/2611.38628)

## 内容

arXiv:2611.38628v1 Announce Type: new
Abstract: A reasoning model can answer a competition problem correctly and still fail once the problem is reworded or given a contradictory premise. The AIMO Interpretability Challenge asks if such fragility can be predicted from the model itself, with almost no labeled data. In the organizer's labeled split, models labeled on the same problem receive the same label, so robustness behaves as a property of the problem. We therefore propose the difficulty probe. Linear probes trained on 497 unlabeled olympiad problems read how long a reference model would reason about a problem, and each model's threshold follows in closed form from class balances. Trained without any robustness label, the probe improves over per-model constants on both tracks, and an ablation credits the gain to the hidden states. On the 34 labeled small-model rows, it is correct on 28, against 18 for constants and 24 for a length-only baseline. We also show why richer approaches failed: labels are decided mostly by an added contradictory premise that models often fail to notice, offline validation ranked candidate methods in the opposite order to the hidden set, and the difficulty-robustness relation reverses on a second population.
