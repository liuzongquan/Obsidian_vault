---
title: "EVOQUANT: Self-Evolving Verifier-Guided Strategy Optimization for Robust Quantitative Trading"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.12455"
tags: ["EVOQUANT", "量化策略优化", "验证器引导"]
---

# EVOQUANT: Self-Evolving Verifier-Guided Strategy Optimization for Robust Quantitative Trading

提出EVOQUANT自进化验证器引导框架，七类策略平均测试夏普从-0.298升至0.538。

[阅读原文](https://arxiv.org/abs/2607.12455)

## 内容

arXiv:2607.12455v4 Announce Type: replace
Abstract: Quantitative strategy optimization remains largely manual, requiring domain experts to identify weak signals, tune risk-control rules, and repeatedly validate iterative revisions. Large language models can accelerate this process, but directly relying on them to rewrite trading strategies often introduces hallucinated edits, strategy drift, and backtest overfitting. We propose EVOQUANT, a self-Evolving Verifier-guided framework for strategy Optimization in Quantitative trading. Our method utilizes LLMs to deeply diagnose performance bottlenecks, generates semantically controlled candidate edits, selects the best strategy through a multi-stage verification pipeline, and distills optimization experience into reusable knowledge for continual self-improvement. We evaluate our method using seven representative strategies: four from the A-share market and three from the Crypto market. Experimental results show that our method significantly improves the Sharpe ratio across all tested strategies: the average test Sharpe increases from -0.298 to 0.538, and the best-performing strategy achieves a 199% relative improvement. Ablation studies and stress tests under stricter conditions further validate the effectiveness and robustness of the framework. Overall, this work transforms quantitative strategy optimization from costly manual trial and error into an automated and verifiable iterative paradigm, offering a new path for applying large language models to financial strategy research.
