---
title: "Benchmarking LLM-Based Investment Advisor Agents for Asset Allocation in the Chinese ETF Market: Overview of NLPCC 2026 Shared Task 4"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.22305"
tags: ["LLM投资代理", "中文ETF", "基准测试"]
---

# Benchmarking LLM-Based Investment Advisor Agents for Asset Allocation in the Chinese ETF Market: Overview of NLPCC 2026 Shared Task 4

NLPCC 2026共享任务发布中文ETF资产配置LLM代理基准，含两个赛道与14个参赛系统。

[阅读原文](https://arxiv.org/abs/2603.22305)

## 内容

arXiv:2603.22305v2 Announce Type: replace-cross
Abstract: Large Language Models (LLMs) convert unstructured financial news into actionable trading strategies, yet standardized end-to-end benchmarks tailored for Chinese market remain scarce. We select common Chinese Exchange-Traded Funds (ETFs) as the investment universe and introduce CN-Buzz2Portfolio, the official benchmark of NLPCC 2026 Shared Task 4. Investment agents take daily trending Chinese financial news and historical ETF price-volume series as inputs to complete news filtering, news-to-ETF mapping and risk-controlled portfolio construction. To facilitate fair comparison, we provide a reproducible Compression--Perception--Allocation baseline compatible with mainstream LLMs. The task contains two ETF allocation tracks: Macro-Asset Allocation and Sector-Rotation Allocation. We adopt chronological data split across 2024--2026 to alleviate overfitting, with final rankings determined by out-of-sample Sharpe ratios on unseen test data. 26 teams registered for the task, and 14 submitted self-designed agent systems. Three core findings emerge: (1) Native LLM reasoning capability cannot translate to superior investment returns, as models show highly differentiated risk-return characteristics; (2) Hybrid frameworks are widely adopted, where LLMs extract textual semantic signals and quantitative modules incorporate price-volume factors and risk constraints; (3) Systems based on identical base LLMs yield distinct results with different signal processing, memory and portfolio construction modules. The project is publicly released at https://github.com/splash-li/NLPCC2026-Shared-Task-4.
