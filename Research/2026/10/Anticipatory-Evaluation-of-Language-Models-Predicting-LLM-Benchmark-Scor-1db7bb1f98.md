---
title: "Anticipatory Evaluation of Language Models: Predicting LLM Benchmark Scores from Descriptions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.20645"
tags: ["EVALCAST", "基准预测", "评估瓶颈"]
---

# Anticipatory Evaluation of Language Models: Predicting LLM Benchmark Scores from Descriptions

提出EVALCAST资源含2290个描述-性能对，研究仅凭任务描述预测LLM基准表现，发现配对难度比较可行而绝对分数回归较难。

[阅读原文](https://arxiv.org/abs/2509.20645)

## 内容

arXiv:2509.20645v4 Announce Type: replace
Abstract: Modern ML research increasingly faces an evaluation bottleneck: building benchmarks and running experiments is costly, slowing iteration. We ask how much can be inferred about evaluation outcomes before experiments, given only a natural-language description of the task and setup. We call this setting anticipatory evaluation. We introduce EVALCAST, a literature-grounded resource of 2,290 description-performance pairs from 1,519 arXiv papers, including a test set of papers published after the model's knowledge cutoff. We evaluate two tasks: predicting absolute performance through regression and comparing benchmark difficulty through pairwise prediction. Experiments with frontier LLMs show that accurate regression remains challenging, while pairwise predictions can recover relative performance ordering under matched settings. Comparable performance on post-cutoff and streaming evaluations suggests that the observed signal is not solely attributable to previously reported results. Overall, EVALCAST provides a resource and evaluation framework for studying anticipatory evaluation and its potential use in prioritizing benchmarks.
