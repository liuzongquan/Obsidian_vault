---
title: "Federated style aware transformer aggregation of representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.18841"
tags: ["FedSTAR", "联邦学习", "风格解耦"]
---

# Federated style aware transformer aggregation of representations

提出FedSTAR，解耦客户端风格与共享内容，用Transformer注意力聚合类原型并降低通信开销。

[阅读原文](https://arxiv.org/abs/2511.18841)

## 内容

arXiv:2511.18841v2 Announce Type: replace-cross
Abstract: Personalized Federated Learning (PFL) faces persistent challenges, including domain heterogeneity from diverse client data, data imbalance due to skewed participation, and strict communication constraints. Traditional federated learning often lacks personalization, as a single global model cannot capture client-specific characteristics, leading to biased predictions and poor generalization, especially for clients with highly divergent data distributions.
To address these issues, we propose FedSTAR, a style-aware federated learning framework that disentangles client-specific style factors from shared content representations. FedSTAR aggregates class-wise prototypes using a Transformer-based attention mechanism, allowing the server to adaptively weight client contributions while preserving personalization.
Furthermore, by exchanging compact prototypes and style vectors instead of full model parameters, FedSTAR significantly reduces communication overhead. Experimental results demonstrate that combining content-style disentanglement with attention-driven prototype aggregation improves personalization and robustness in heterogeneous environments without increasing communication cost.
