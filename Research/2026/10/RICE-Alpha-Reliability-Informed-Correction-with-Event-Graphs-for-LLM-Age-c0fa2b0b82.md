---
title: "RICE-Alpha: Reliability-Informed Correction with Event Graphs for LLM-Agent Stock Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.34004"
tags: ["RICE-Alpha", "事件图", "股票预测"]
---

# RICE-Alpha: Reliability-Informed Correction with Event Graphs for LLM-Agent Stock Forecasting

RICE-Alpha用事件图与可靠性校准残差修正做股票打分，美港市场净夏普达1.656与1.725。

[阅读原文](https://arxiv.org/abs/2609.34004)

## 内容

arXiv:2609.34004v2 Announce Type: cross
Abstract: Equity-relevant news evolves through temporally dependent corporate events, making historical information useful only when event continuity, information availability, and transition reliability are modeled. Existing LLM-based financial agents incorporate historical evidence, yet they provide limited support for preserving issuer-specific chronology under point-in-time constraints and for identifying when historical transitions contribute information beyond the current forecast. We present RICE-Alpha (Reliability-Informed Correction with Event Graphs), a point-in-time stock-scoring framework that separates a history-aware multi-view Base Alpha from a reliability-calibrated residual correction derived from historical event continuation. A Multi-Tier Memory Layer grounds news interpretation in temporally eligible issuer-specific history, while a Typed Event Agent constructs event states whose successor relations are formed within issuers and pooled across firms only after valid local pairing. Matured transitions are calibrated by their empirical reliability, and the resulting graph signal is residualized against the Base Alpha and technical view to obtain the RICE Delta. On daily Nasdaq-100 and Hang Seng Index panels from 2024 to 2026, RICE-Alpha achieves the strongest results among the evaluated LLM-based agents and momentum across four predictive and four portfolio-level metrics. Its ICIR more than doubles that of the strongest baseline, while net Sharpe ratios reach 1.656 and 1.725 in the U.S. and Hong Kong, respectively. U.S. ablations further show significant reductions in IC and RankIC after Holm adjustment when major components are removed. These results indicate that historical event continuation adds incremental information when it is temporally grounded, reliability-calibrated, and introduced as a residual correction to a multi-view forecast.
