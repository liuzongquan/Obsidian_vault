---
title: "CausalNTP: A World-Model Recipe for Causal Next-Token Prediction under Noisy Training-data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28369"
tags: ["CausalNTP", "因果推断", "下一token预测"]
---

# CausalNTP: A World-Model Recipe for Causal Next-Token Prediction under Noisy Training-data

论文指出现有NTP训练无法仅依赖因果相关token预测，并提出CausalNTP提升分布外泛化。

[阅读原文](https://arxiv.org/abs/2611.28369)

## 内容

arXiv:2611.28369v1 Announce Type: new
Abstract: This paper shows that transformer networks trained with next-token prediction (NTP) and gradient descent do not learn to make predictions using only causally-relevant tokens in the left context, irrespective of the causal ordering of tokens during training, and identifies the learning deficiencies responsible. We introduce a causal world-model setup, for which, we characterize the Bayes-optimal predictor under the causal view of the data. We then prove that, a function that distills its predictions to non-causal views of data, when realized under Occam's Razor, recovers the true causal predictor. Based on this analysis we propose CausalNTP, a practical training algorithm that approximates this theoretical recipe and trains transformers to depend only the causally relevant tokens in left-context. Empirically in the world-model setup, CausalNTP achieves out-of-distribution generalization that vanilla NTP cannot due to its theoretical limits, regardless of data and model scale. We show similar gains and behavior in the natural language question-answering setting as a proof-of-concept.
