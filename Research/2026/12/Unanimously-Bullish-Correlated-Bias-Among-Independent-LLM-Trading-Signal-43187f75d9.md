---
title: "Unanimously Bullish: Correlated Bias Among Independent LLM Trading Signals, and Why Per-Call and Portfolio Scoring Disagree"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38503"
tags: ["LLM交易信号", "相关性偏差", "投资组合"]
---

# Unanimously Bullish: Correlated Bias Among Independent LLM Trading Signals, and Why Per-Call and Portfolio Scoring Disagree

分析Claude/Gemini/DeepSeek交易信号，发现误差高度相关，组合多数正确率低于独立投票假设。

[阅读原文](https://arxiv.org/abs/2611.38503)

## 内容

arXiv:2611.38503v1 Announce Type: new
Abstract: Trading systems that combine several large language models assume the models err independently. We test this on a live ledger of daily calls from Claude, Gemini and DeepSeek on large US-listed stocks. When all three call the same stock, 97.0 % of calls in calm markets and 95.6 % after a fall are unanimous Buys. Their errors are highly correlated (rho = 0.96), so they act as 1.03 effective voters, and their majority is right 59.9 % of the time against 64.9 % for independent voters. A correlated-jury proposition gives this loss in closed form. The dominant all-Buy outcome is right a few points more often than the market rises, and a simple model shows that a strong shared bias drives that gap to zero. We then ask where the edge of a role-split policy comes from; the policy buys on a game-theoretic combination of the models and exits on the one model that dissents. The answer depends on how it is scored. Per call, it has the lowest market beta (0.69, because its Sells enter with negative beta), its exits cannot be told apart from random exits on the same dates (p = 0.16), and whether its alpha excludes zero depends on the interval method. As the dollar portfolio its trades imply, its invested dollars have a beta of 1.63 and an alpha against the Nasdaq-100 of +51 % a year (t = +2.00, not deflated), equal to that of its entry source; no difference in alpha per dollar from the exits is detectable, though they limit the capital at risk, and most of the edge comes from two stocks. All results are in sample, since the rules were developed on the same data. Per-call and portfolio scoring can thus give different verdicts on the same policy. For production, position limits help every signal source as risk control, and DeepSeek's share of Sells is a borderline signal of the market's next move.
