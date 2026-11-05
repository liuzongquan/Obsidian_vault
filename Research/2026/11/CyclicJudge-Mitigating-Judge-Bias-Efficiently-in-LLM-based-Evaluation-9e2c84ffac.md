---
title: "CyclicJudge: Mitigating Judge Bias Efficiently in LLM-based Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.01865"
tags: ["CyclicJudge", "LLM评审偏差", "轮转分配"]
---

# CyclicJudge: Mitigating Judge Bias Efficiently in LLM-based Evaluation

提出CyclicJudge轮转分配评审，降低LLM-as-judge偏差并稳定模型排名。

[阅读原文](https://arxiv.org/abs/2603.01865)

## 内容

arXiv:2603.01865v4 Announce Type: replace
Abstract: LLM-as-judge evaluation has become standard practice for open-ended model assessment; however, judges exhibit systematic biases that cannot be averaged out by increasing the number of scenarios or generations. These biases are often similar in magnitude to the model differences that benchmarks are designed to detect, resulting in unreliable rankings when single-judge evaluations are used. We introduce a variance decomposition that partitions benchmark score variance into scenario, generation, judge, and residual components. Based on this analysis, CyclicJudge, a round-robin assignment of judges to scenarios, is demonstrated to be the optimal strategy for a fixed judge panel and judge-call budget: it cancels the average additive judge offsets while matching the cost of single-judge evaluation. Empirical results on MT-Bench and MindEval validate the effectiveness of CyclicJudge as predicted, across both general-purpose and domain-specific evaluation settings, reducing benchmark score variance and stabilizing the resulting model ranking.
