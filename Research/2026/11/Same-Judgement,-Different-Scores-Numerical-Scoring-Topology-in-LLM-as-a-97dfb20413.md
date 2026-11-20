---
title: "Same Judgement, Different Scores: Numerical Scoring Topology in LLM-as-a-Judge Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26077"
tags: ["LLM-as-a-Judge", "评分拓扑", "评测校准"]
---

# Same Judgement, Different Scores: Numerical Scoring Topology in LLM-as-a-Judge Evaluation

系统研究数值评分方案的分辨率、偏移与边界设计如何影响LLM评审分数、校准与鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.26077)

## 内容

arXiv:2611.26077v1 Announce Type: new
Abstract: LLMs are increasingly used as automated evaluators to reduce the cost and time required for human annotation. However, the role of scoring-scheme design in the reliability of LLM-as-a-Judge evaluation remains underexplored. To address this problem, we introduce numerical scoring topology, which characterizes the structural design of a scoring scheme in terms of its scale width, granularity, offset, symmetry, and boundary placement. Building on this definition, we conduct the first systematic study of how numerical scoring topology influences zero-shot LLM-as-a-Judge evaluation across diverse benchmarks and judge models. Our results show that numerical scoring topology systematically affects judge scores, calibration, and robustness, particularly in judgment-intensive evaluations. Shifted and narrow ranges tend to induce some of the largest score deviations across many settings. We further find that stronger and larger judge models generally achieve higher discriminative validity and greater robustness to scoring-topology changes. These findings suggest that numerical scoring topology should be treated as an integral component of LLM-as-a-Judge evaluation and highlight the need for more principled and standardized scoring protocols.
