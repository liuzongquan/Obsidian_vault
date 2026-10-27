---
title: "\"High-Quality\" Data for Early-Stage Instruction Tuning: An Empirical Study of Data Quality Metrics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33969"
tags: ["指令微调", "数据质量指标"]
---

# "High-Quality" Data for Early-Stage Instruction Tuning: An Empirical Study of Data Quality Metrics

论文在固定微调预算下比较多种样例级数据质量指标对训练收益的预测力，发现响应占比所刻画的答案密度是更稳健可迁移的预测指标。

[阅读原文](https://arxiv.org/abs/2610.33969)

## 内容

arXiv:2610.33969v1 Announce Type: new
Abstract: "Data quality" is widely invoked in instruction tuning, but the term is often underspecified. We study it as an operational property by asking which simple example-level metrics, drawn from prior work on data selection, text quality, and instruction tuning, best predict training utility under a fixed finetuning budget. For each metric, we sort instruction-response examples by score, partition them into low, middle, and high bins with roughly equal token mass, finetune separately on each bin, and compare validation perplexity and LLM-as-judge scores for the models' generated answers as a function of cumulative training tokens. Our results suggest that answer-dense supervision, as captured by response ratio, is a stronger and more portable predictor of instruction-tuning utility than commonly used alternative proxies.
