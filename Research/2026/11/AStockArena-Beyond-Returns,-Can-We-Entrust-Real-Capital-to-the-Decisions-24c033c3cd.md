---
title: "AStockArena: Beyond Returns, Can We Entrust Real Capital to the Decisions of Financial Agents?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00515"
tags: ["AStockArena", "金融智能体", "决策审计"]
---

# AStockArena: Beyond Returns, Can We Entrust Real Capital to the Decisions of Financial Agents?

提出AStockArena实时决策审计基准，评估13个模型3198次交易决策，72.99%决策点存在至少一项审计缺口。

[阅读原文](https://arxiv.org/abs/2611.00515)

## 内容

arXiv:2611.00515v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) are increasingly used in dynamic financial trading, yet real-time trading benchmarks mainly evaluate agents by cumulative returns and risk-adjusted performance. Such outcome metrics cannot show whether trades are faithfully reported, supported by available evidence, and consistent with account states. We introduce AStockArena, a real-time decision-auditing benchmark for continuous trading in China's A-share market. Under shared market conditions and execution constraints, we evaluate 13 open- and closed-source models over 3,198 sequential decisions. AStockArena reconstructsthe actions actually posted to accounts by aligning reports, trade requests, execution responses, and account states, and audits them with eight checks spanning execution traceability (O), evidence sufficiency (RK), and financial meta-awareness (B), combining record verification with consensus expert annotation. Of 1,070 trading points, 72.99% exhibit at least one audit gap; model-level rates range from52.2% to 91.2%, with evidence gaps most prevalent. Historical trade-filtering replay further shows thatportfolio outcomes are sensitive to these flagged trades. Decision-process auditing thus offers a verifiable complement to return-based evaluation of financial agents.
