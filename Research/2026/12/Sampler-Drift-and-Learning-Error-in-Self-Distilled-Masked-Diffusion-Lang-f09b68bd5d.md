---
title: "Sampler Drift and Learning Error in Self-Distilled Masked Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39463"
tags: ["采样器漂移", "掩码扩散", "自蒸馏"]
---

# Sampler Drift and Learning Error in Self-Distilled Masked Diffusion Language Models

分析掩码扩散模型自蒸馏中的采样器漂移与学习误差，在LLaDA-8B和Dream-7B四轮自蒸馏中观测到显著偏移。

[阅读原文](https://arxiv.org/abs/2611.39463)

## 内容

arXiv:2611.39463v1 Announce Type: cross
Abstract: Masked diffusion language models decode several tokens per step, sampling them independently given the decoded context, and a growing set of methods trains them on their own outputs. Such a loop drifts even when learning is perfect, because a parallel sampler $S$ does not reproduce the distribution it samples from; a self-distilled model may be degraded by its sampler or by its training, and its outputs do not show which. We study one round as the map $q\mapsto\lambda p+(1-\lambda)S(q)$, with a fraction $\lambda$ of real data $p$, and give tools that tell the two sources apart. Under perfect learning, schedules that do not look at the state multiply each interaction among positions, near independence, by an explicit factor per round, and real data set the fixed point; far from independence, one round can make a rare event frequent; with $n$ tokens per step and an end-token probability that ignores content, a round lowers the probability of no end token before a block end at most to its $n$-th power, a speed limit. In small models with exact conditionals, neighbouring dependence follows the map under such schedules and keeps drifting under deterministic confidence rules, where the map stops. In four rounds of self-distilling LLaDA-8B and Dream-7B with random remasking, the mean position of the first end token moves from $199.4$ to $47.0$ and from $169.6$ to $52.9$ while text continues after it; in the first round of both models, learning error moves it about as far as the trained model's parallel step, which stays within the speed limit; LLaDA's round exceeds the limit through learning error. With low-confidence remasking, the rule used in practice, answers grow more alike and, unless filtered, accuracy falls.
