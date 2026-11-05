---
title: "Anduin: A sybil-resistant agentic marketplace reputation system"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05586"
tags: ["Anduin", "女巫攻击", "智能体市场"]
---

# Anduin: A sybil-resistant agentic marketplace reputation system

论文基于6600万笔链上交易提出抗女巫攻击的智能体服务商评分算法，操纵成本高约23倍。

[阅读原文](https://arxiv.org/abs/2611.05586)

## 内容

arXiv:2611.05586v1 Announce Type: new
Abstract: As autonomous AI agents enter permissionless onchain markets, selecting new service providers remains a core challenge. Existing reputation systems depend on scarce resources like human curation, identity credentials, or voluntary reviews, while naive volume rankings are vulnerable to Sybil attacks.
We evaluate whether existing onchain payment histories can yield provider ratings that are resilient against Sybil attacks. Using a 157-day dataset comprising 66M agentic transactions worth $6.1M across 16 blockchains, we model payment flows as a bipartite graph between buyers and providers. A provider's rating is derived from graph paths linked to a buyer's existing trusted network. We propose three Sybil-resistant rating algorithms: a max-flow rating and two relaxed algorithms optimized for stronger rating performance.
Evaluating these algorithms against simulated adversaries across 813 buyers, we show that rating manipulation costs 20% of those buyers' total spend and is around 23x harder to manipulate than the standard similarity rule (collaborative filtering).
