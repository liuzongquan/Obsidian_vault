---
title: "NoLBERT Calls It: What Managers Will Say, and When the Market Knows It"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41813"
tags: ["NoLBERT", "财报电话会", "Kalshi"]
---

# NoLBERT Calls It: What Managers Will Say, and When the Market Knows It

NoLBERT-Mentions用前两次财报会文本预测高管用词，在70231份Kalshi合约上改善Brier分数并可获利。

[阅读原文](https://arxiv.org/abs/2611.41813)

## 内容

arXiv:2611.41813v1 Announce Type: cross
Abstract: Kalshi sells contracts that pay a dollar if a company's executives say a given word on their next earnings call. We show that a language model with no view of the future can forecast these words, and that a week before the call it knows something the market does not. NoLBERT-Mentions reads a firm's two previous calls through NoLBERT-Calls, an encoder pretrained on text from 1976 to 1995 and adapted to calls up to 2023, and adds the word's mention history. On 70,231 contracts from 2025-26 calls it improves on a history-only model by 2.7% in Brier score, level with encoders pretrained on modern financial and web text. Added to the Kalshi price a week before the call, it cuts the price's Brier score by 2.3%; the price then moves a third of the way toward the model, as far as the outcomes justify, and has caught up by the hour of the call. Trading on the disagreement earns +5.4 cents per contract after fees on later calls (t = 3.7), against +0.3 cents for the same rule on the price alone. Backtests on the years an encoder has read flatter FinBERT-Calls 5.5 times as much as NoLBERT-Calls.
