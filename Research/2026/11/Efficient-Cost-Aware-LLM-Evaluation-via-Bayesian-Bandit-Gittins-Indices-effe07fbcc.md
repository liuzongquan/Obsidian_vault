---
title: "Efficient Cost-Aware LLM Evaluation via Bayesian Bandit Gittins Indices"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.25645"
tags: ["GittinsEval", "贝叶斯bandit", "LLM评测"]
---

# Efficient Cost-Aware LLM Evaluation via Bayesian Bandit Gittins Indices

将LLM配置选择建模为成本感知贝叶斯bandit，1%-2%穷举成本接近零简单遗憾。

[阅读原文](https://arxiv.org/abs/2609.25645)

## 内容

arXiv:2609.25645v3 Announce Type: replace-cross
Abstract: Exhaustively evaluating every candidate LLM configuration on every benchmark item to identify a high-performing one is costly. We formulate configuration selection as a cost-aware Bayesian bandit problem and propose GittinsEval, inspired by Bayesian-optimal Gittins-index policies for Markov chain selection. We augment this policy with a separate anytime recommendation rule over both fully and partially evaluated configurations, using an LCB-style score to account for posterior uncertainty. GittinsEval is computationally efficient, requiring only lightweight online updates after offline precomputation. Across tasks with varying numbers of candidates and examples, GittinsEval is consistently competitive, with particularly strong gains over the Bayesian optimization baselines on few-candidate large-example benchmarks and over cost-unaware frequentist baselines on large-candidate tasks. Crucially, GittinsEval often attains near-zero simple regret using only 1%-2% of the exhaustive-evaluation cost; it also offers a stopping rule that typically triggers at 1%-10% with an appropriate cost--quality tradeoff parameter.
