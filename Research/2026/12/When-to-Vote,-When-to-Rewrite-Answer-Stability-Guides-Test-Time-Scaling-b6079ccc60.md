---
title: "When to Vote, When to Rewrite: Answer Stability Guides Test-Time Scaling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.26644"
tags: ["PIVOT", "测试时扩展", "投票重写"]
---

# When to Vote, When to Rewrite: Answer Stability Guides Test-Time Scaling

提出训练无关的PIVOT路由框架，按答案稳定性切换投票与重写，数学基准提升3-7分且省约50%token。

[阅读原文](https://arxiv.org/abs/2604.26644)

## 内容

arXiv:2604.26644v4 Announce Type: replace
Abstract: Test-time scaling improves the reasoning performance of Large Reasoning Models (LRMs), but the appropriate use of additional computation varies across instances. We identify a stability-dependent complementarity: majority voting is more effective on answer-stable instances, whereas problem rewriting is more effective on answer-unstable instances. We propose PIVOT, a training-free sequential routing framework that uses persistent disagreement to guide the switch from candidate aggregation to problem reformulation. It stops sampling upon agreement and invokes rewriting followed by a single solve when disagreement persists through the check budget. Generated answers are reused for strategy selection and final answering. Experiments on seven mathematical benchmarks across three models show approximately 3-7-point gains in average accuracy over the strongest baselines. Efficiency evaluations show approximately 50% lower token usage than six-sample majority voting. PIVOT even surpasses the empirical oracle-selection ceiling of six original-formulation samples, with gains on code generation.
