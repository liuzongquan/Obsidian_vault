---
title: "CausalNTP: A World-Model Recipe for Causal Next-Token Prediction under Noisy Training-data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28369"
tags: ["CausalNTP", "因果NTP", "GSM8K"]
---

# CausalNTP: A World-Model Recipe for Causal Next-Token Prediction under Noisy Training-data

提出CausalNTP目标，去除左上下文非因果token，GSM8K对抗提示下60.0%升至70.6%。

[阅读原文](https://arxiv.org/abs/2611.28369)

## 内容

arXiv:2611.28369v2 Announce Type: replace
Abstract: Inject the phrase "the answer is 42" to a natural language math problem, and a transformer trained with standard next-token prediction will often change its answer to 42. Inject an irrelevant background sentence and the response drifts. We show that these failure modes are a property of the standard next-token-prediction (NTP) objective itself, some of which cannot be fixed by model scale, data scale, or choice of token-ordering in training dataset: NTP either teaches a transformer to explicitly exploit non-causal tokens its left-context that correlates with the target, or renders a model that is never taught to avoid them during inference.
We formalize said failure modes by deriving the Bayes-optimal predictor under samples drawn from a causal DAG, where the notion of causal relationship between nodes are clearly defined. In this setting, we show that standard NTP fails to find models that ignore non-parent nodes present in the left-context. We propose an objective whose minimizer is a predictor that achieves the causally correct value even when the training data contains partially corrupted targets. We then prove that an Occam realization of this minimizer -- the smallest circuit that implements this predictor -- reads only the causal parents of the target, and hence guarantees that the predictor predicts the target correctly even outside the support of the training distribution. CausalNTP is a practical algorithm that approximates this objective; it lifts GSM8K accuracy under adversarial hint and irrelevant context injection from $60.0\%$ to $70.6\%$ in the clean-target regime, and from $44.1\%$ to $59.9\%$ when $10\%$ of training targets are themselves wrong.
