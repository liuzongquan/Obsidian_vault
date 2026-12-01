---
title: "How Much Do Language Models Already Know About AI Systems on a Benchmark?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40090"
tags: ["基准预测", "Claude", "系统准确率"]
---

# How Much Do Language Models Already Know About AI Systems on a Benchmark?

让Claude仅凭系统名与少量样例预测基准准确率，在训练截止前的七个基准上解释50-89%的系统间差异。

[阅读原文](https://arxiv.org/abs/2611.40090)

## 内容

arXiv:2611.40090v1 Announce Type: cross
Abstract: We predict if an AI system will answer each question of a benchmark correctly, starting before we see any of its graded answers. Claude reads the name of the system, a few public facts and a few sample questions, and estimates its accuracy. On seven public benchmarks not used in development, each with at least 25 systems, the estimates explain 50 to 89% of the true differences in accuracy between systems. This share shows the builders of a benchmark how much of the differences between known systems a language model can already guess. The prompt has no results of these benchmarks, but the benchmarks and the systems all predate the training cutoff of Claude Opus 5.5. On eight benchmarks released after the cutoff, estimates without sample questions order systems little better than their release dates. Before the first graded answer, the estimate is about as accurate as four to eight graded answers. In simulation, it gives most of the gain of the language-model parts of our submitted predictor. In trial runs of the Predictive AI Evaluation Competition at NeurIPS 2026, it made the Brier score on hidden benchmarks before the first answer about a fifth lower than a 50% guess. We release a script that computes this share for other benchmarks with at least 25 measured systems.
