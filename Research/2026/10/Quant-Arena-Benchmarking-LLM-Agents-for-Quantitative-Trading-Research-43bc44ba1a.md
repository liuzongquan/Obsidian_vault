---
title: "Quant-Arena: Benchmarking LLM Agents for Quantitative Trading Research"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30113"
tags: ["Quant-Arena", "量化交易", "GPT-6 Astra"]
---

# Quant-Arena: Benchmarking LLM Agents for Quantitative Trading Research

Quant-Arena在真实A股数据上评测LLM端到端量化研究，GPT-6 Astra得分最高但无模型跑赢等权基准。

[阅读原文](https://arxiv.org/abs/2610.30113)

## 内容

arXiv:2610.30113v1 Announce Type: cross
Abstract: Quantitative research is an iterative loop: a researcher proposes a market hypothesis, implements it as an executable signal, tests it on historical data, and decides what to keep. Existing benchmarks score formulas, code, or individual trading decisions, leaving open whether large language models (LLMs) can complete this loop and produce strategies that work beyond the research period. We introduce Quant-Arena, a benchmark and public leaderboard for end-to-end quantitative research on real A-share market data. A model constructs features and stock-scoring code, receives feedback only on 2022--2023, and freezes one strategy for assessment on the sealed year 2024. A cash-account evaluator applies trading constraints and costs, including market impact estimated from a simulated order book. Scores are dominated by realized excess return and complemented by signal quality and the diversity of features used by the strategy. We evaluate nine frontier models, among which GPT-6 Astra scores highest; yet no model beats the equal-weight market in 2024. Quant-Arena is open to submissions from any model or agent harness.
