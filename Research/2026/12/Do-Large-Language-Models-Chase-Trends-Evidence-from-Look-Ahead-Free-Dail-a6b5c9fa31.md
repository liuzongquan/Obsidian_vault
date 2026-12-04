---
title: "Do Large Language Models Chase Trends? Evidence from Look-Ahead-Free Daily Forecasts of the Nasdaq-100"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04972"
tags: ["纳斯达克100", "LLM预测", "前瞻测试"]
---

# Do Large Language Models Chase Trends? Evidence from Look-Ahead-Free Daily Forecasts of the Nasdaq-100

让五个LLM前瞻性预测纳斯达克100，32527次预测显示外推趋势，无一胜无变化基准。

[阅读原文](https://arxiv.org/abs/2612.04972)

## 内容

arXiv:2612.04972v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly asked to read and forecast markets, but most evaluations score them on history the models may have memorized. We run a prospective test instead. Five LLMs, all released before the test period, forecast the Nasdaq-100 index every trading day from September 2, 2025, to November 23, 2026, giving point forecasts and 80% intervals 1, 5 and 21 trading days ahead. We vary the price history in the prompt (5, 20 or 60 days) and the framing (an anonymized series, the named index, or the named index with a time-gated news search tool), and we certify the absence of look-ahead with a scramble test. Across 32,527 forecasts, the models extrapolate. The one-day forecast loads positively on the latest daily return in 41 of 45 model-framing-window cells, whereas the realized coefficient is -0.083, and forecast errors are predictable from that return in 34 cells. The weights on past returns have a median half-life of 1.8 trading days that does not grow with the history shown (median elasticity -0.007): more history dilutes the latest return instead of lengthening memory. The stated 80% intervals cover 67%, 60% and 57% of outcomes at the three horizons. They follow a textbook $\pm 1.28\sigma\sqrt{h}$ rule centered on the extrapolated point, and none beats a zero-centered volatility interval on the interval score. No configuration beats a no-change forecast in squared error, directional accuracy is at chance, and no long-short rule beats buy-and-hold after accounting for sampling error. Forecasts from 5-day windows turn bearish a median of 5 trading days after market peaks; forecasts from 60-day windows take 21.
