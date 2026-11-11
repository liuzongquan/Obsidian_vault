---
title: "Market Regime Council for Dynamic Credit Assignment in Multi-Agent LLM Decision Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.24490"
tags: ["MRC", "Shapley", "多智能体LLM"]
---

# Market Regime Council for Dynamic Credit Assignment in Multi-Agent LLM Decision Systems

提出MRC用Shapley信用分配协调多智能体LLM投资组合，在1037个交易日回测取得1.51夏普。

[阅读原文](https://arxiv.org/abs/2605.24490)

## 内容

arXiv:2605.24490v2 Announce Type: replace
Abstract: Multi-agent LLM decision systems for portfolio management still lack a principled way to assign credit across specialist agents, remain vulnerable to cold-start dominance under regime shifts, and offer limited transparency into how final allocations are formed. We propose Market Regime Council (MRC), an online credit-assignment mechanism over coalitions of specialist agents, with portfolio management as the downstream task. MRC computes exact Shapley credits across all single, pairwise, and Grand-coalition outputs for online agent weighting. Instantiated with N=3 specialist agents, at each trading period, MRC recomputes coalition-based Shapley weights from exponentially weighted performance histories, uses a Bayesian adaptive mixture to stabilize early periods, applies regime-dependent multipliers to adjust agent authority, and records each rebalance through a five-layer causal trace. Over 1,037 trading days across 13 crypto assets and five seeds, MRC achieves a Sharpe ratio of 1.51 and a cumulative return of 440.1%, ranking first on CR, SR, and IR among active baselines and attaining the lowest MDD among active methods. Ablation results show that the gains come from Shapley-weighted integration across coalition outputs rather than from any single stage in isolation. Code and demo data are available open source.
