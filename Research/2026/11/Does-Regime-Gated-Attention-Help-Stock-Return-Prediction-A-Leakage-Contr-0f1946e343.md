---
title: "Does Regime-Gated Attention Help Stock Return Prediction? A Leakage-Controlled, Pre-Registered Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.29347"
tags: ["制度门控注意力", "股票预测", "负结果"]
---

# Does Regime-Gated Attention Help Stock Return Prediction? A Leakage-Controlled, Pre-Registered Evaluation

在防泄漏预注册协议下重评制度门控注意力，发现其门控与上下文组件近乎失效且未超越历史均值。

[阅读原文](https://arxiv.org/abs/2606.29347)

## 内容

arXiv:2606.29347v2 Announce Type: replace-cross
Abstract: Regime-aware attention is an appealing inductive bias for stock-return prediction, but claims about it are rarely tested under leakage-controlled, out-of-sample conditions. We re-examine the Adaptive Financial Transformer (AFT), which biases self-attention with feature-group similarities weighted by gates that a market-regime encoder produces. First, on a single stock under a corrected protocol (aligned and purged windows, identical test dates for all models, cost-aware non-overlapping backtests, five seeds, Diebold-Mariano tests), no learned model beats the historical-mean forecast. The AFT's regime and context components are numerically inert: the learned gates have 0.9982 of maximal entropy, the context bias has 0.020 of the scale of the attention logits, and we show that the product of two simplex-normalised weightings attenuates it by a factor 1/G. Removing these components changes nothing. Second, we build a point-in-time S&P 500 panel (500 stocks, 1,390,254 stock-days) with 63 stationary features whose causality is verified exactly, and evaluate a model zoo and a layered meta-model with yearly walk-forward refits, a development period (2016-2022) and a sealed, pre-registered holdout (2023-2025). Cross-sectional breadth turns weak signals into detectable ones; the AFT is statistically indistinguishable from a vanilla Transformer and less stable than gradient boosting or ridge regression; six learned meta-learners fail to beat an equal-weight rank combination; and a hysteresis rule roughly halves turnover. On the holdout, the pre-registered primary system (21-day horizon) fails (rank IC 0.0003, one-sided p=0.49), whereas the same system at a 5-day horizon, a pre-registered secondary result, attains a rank IC of 0.0172 (one-sided p=0.038) and a net long-short Sharpe ratio of 0.34 at 5 bp per side. Code: https://github.com/Dishan18/FinancialTransformer
