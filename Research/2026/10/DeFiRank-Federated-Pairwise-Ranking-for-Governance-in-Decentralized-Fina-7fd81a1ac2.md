---
title: "DeFiRank: Federated Pairwise Ranking for Governance in Decentralized Financial Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12916"
tags: ["DeFiRank", "联邦排序", "NDCG@15"]
---

# DeFiRank: Federated Pairwise Ranking for Governance in Decentralized Financial Networks

提出面向去中心化金融治理的联邦成对排序框架DeFiRank，不共享私有交易数据协同训练，NDCG@15约0.87略低于集中式0.92且排序稳定性相当。

[阅读原文](https://arxiv.org/abs/2610.12916)

## 内容

arXiv:2610.12916v1 Announce Type: new
Abstract: Existing governance approaches in decentralized financial networks rely on manual review processes conducted by human committees, which introduces subjective bias, creates a scalability bottleneck under high network volume, and fails to capture complex behavioural patterns and evolving network dynamics. To address these limitations, we propose \name, a federated learning-based pairwise ranking framework in which multiple institutions collaboratively train a ranking model without sharing their private transaction data. This collaborative learning enables the model to capture network-wide behavioural patterns that signify strong network participation and directly contribute to the network effect, including diversity of counterparties, usage of multiple applications, and frequency of transactions. The proposed system ranks providers based on the authenticity of their actions, promoting genuine contributors and demoting those exhibiting suspicious behaviour. We evaluate \name\ on a real-world blockchain transaction dataset. Results demonstrate that the federated approach achieves ranking performance modestly below the centralized baseline (NDCG@15: $\approx$0.87 vs.\ $\approx$0.92) while preserving data privacy and matching its ranking stability (Kendall $\tau$: $\approx$0.70 for both regimes), producing reliable governance decisions, including provider promotion and demotion (648 and 39 unique providers, respectively), without requiring centralized access to sensitive transaction data.
