---
title: "EPSBench: Benchmarking LLM Agents for Earnings Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38293"
tags: ["EPSBench", "盈利预测", "Agent基准"]
---

# EPSBench: Benchmarking LLM Agents for Earnings Forecasting

发布149个公司季度的盈利预测基准，三款模型点误差与分析师共识无显著差异，名义80%区间实际覆盖率仅37-70%。

[阅读原文](https://arxiv.org/abs/2610.38293)

## 内容

arXiv:2610.38293v1 Announce Type: cross
Abstract: Quarterly earnings forecasting requires an agent to connect financial evidence to the income-statement line items that produce a company's reported earnings. We introduce EPSBench, a benchmark for studying this ability across 149 firm-quarters from 86 US companies. Agents read a fixed collection of filings, earnings-call transcripts, and news, then estimate company-specific income-statement drivers with cited evidence. A shared accounting calculator converts these estimates into GAAP diluted earnings per share (EPS), providing a common basis for comparing forecast assumptions. We evaluate six models under a common harness, assessing point forecast error relative to date-matched analyst consensus and checking whether their prediction intervals achieve the stated coverage. Three models show no detectable paired difference in point forecast error from consensus, and three have higher error. Across all six models, nominal 80% intervals contain reported EPS in only 37--70% of runs that return an interval, and most misses fall above the upper bound because the forecasts run low. The driver records trace most of the error gap between models to operating-income estimates.
