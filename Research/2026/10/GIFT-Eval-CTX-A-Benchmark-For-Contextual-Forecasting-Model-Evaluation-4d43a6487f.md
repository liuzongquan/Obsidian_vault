---
title: "GIFT-Eval-CTX: A Benchmark For Contextual Forecasting Model Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17794"
tags: ["GIFT-Eval-CTX", "上下文预测", "时序基准"]
---

# GIFT-Eval-CTX: A Benchmark For Contextual Forecasting Model Evaluation

发布GIFT-Eval-CTX基准，含20数据集1万实例，结构化效应使相对MASE降40.7%。

[阅读原文](https://arxiv.org/abs/2610.17794)

## 内容

arXiv:2610.17794v1 Announce Type: cross
Abstract: Contextual forecasting seeks to improve time series forecasting by incorporating forward-looking information, such as planned events, external conditions, and expert expectations. However, reliable evaluation remains difficult: existing benchmarks often have limited domain coverage, lack standardized history-future splits, or provide text that is not guaranteed to inform the future. We introduce GIFT-Eval-CTX, a benchmark that isolates whether forecasting methods can translate verified future information into accurate numerical trajectories. Built upon GIFT-Eval, GIFT-Eval-CTX contains 10,000 instances across 20 datasets. Each instance provides structured effects derived from the realized future: Macro effects describe horizon-wide behavior, while Micro effects specify localized changes. We construct these annotations with an agentic pipeline combining LLM-based discovery and deterministic code validation. We benchmark TSFMs, frontier LLMs, and tool-using agentic systems. The results show that structured effects reduce aggregate relative MASE by 40.7% for GPT-5.6 Sol and 29.6% for Claude Opus 4.8 relative to history-only prompting. The evaluated MoiraiAgent system achieves the best overall result. We further analyze the contributions of structured effects and agentic systems to performance, and identify opportunities for future research.
