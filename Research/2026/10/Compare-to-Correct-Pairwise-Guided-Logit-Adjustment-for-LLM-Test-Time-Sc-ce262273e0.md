---
title: "Compare to Correct: Pairwise-Guided Logit Adjustment for LLM Test-Time Scaling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18583"
tags: ["测试时扩展", "成对比较", "PGLA"]
---

# Compare to Correct: Pairwise-Guided Logit Adjustment for LLM Test-Time Scaling

提出成对引导的logit调整PGLA，用支持不同答案的路径间成对置信比较补偿投票支持不足，在10个基准7个模型上验证有效。

[阅读原文](https://arxiv.org/abs/2610.18583)

## 内容

arXiv:2610.18583v1 Announce Type: new
Abstract: Sampling-based test-time scaling enhances LLM reasoning by aggregating multiple reasoning paths for the same query. Existing methods use answer frequencies or path confidence to compute candidate scores, which do not explicitly characterize comparisons between competing answers. Inspired by the Condorcet principle in social choice theory, we introduce pairwise confidence comparisons between paths supporting different answers to capture answer-level comparative advantage. We combine this comparative evidence with voting support through a KL-regularized objective. Theoretically, we show that this comparative-advantage is equivalent to the adjustment to the traditional voting logits. In this way, our proposed Pairwise-Guided Logit Adjustment (PGLA) framework allows comparative evidence to compensate for weaker voting support and correct voting-based ranking errors. Experiments on 10 challenging benchmarks including mathematical reasoning, knowledge reasoning, and code generation with 7 models ranging from 1.7B to 32B parameters speak to the effectiveness of this plug-and-play term. Additional evaluations with external reward scores and online sampling further demonstrate its applicability.
