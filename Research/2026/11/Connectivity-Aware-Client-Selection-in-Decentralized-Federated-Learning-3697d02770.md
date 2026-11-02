---
title: "Connectivity-Aware Client Selection in Decentralized Federated Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41570"
tags: ["去中心联邦学习", "客户端选择", "谱图"]
---

# Connectivity-Aware Client Selection in Decentralized Federated Learning

用图拉普拉斯谱性质与热核相似度做去中心联邦学习客户端选择，消息量减半且精度接近全广播。

[阅读原文](https://arxiv.org/abs/2610.41570)

## 内容

arXiv:2610.41570v1 Announce Type: new
Abstract: Decentralized federated learning (DFL) has emerged as a scalable alternative to centralized federated learning, removing the single point of failure and communication bottleneck at the server. However, most existing decentralized approaches rely on full-neighborhood broadcasting, where each client transmits its model update to all of its neighbors in each communication round. While effective, this results in significant communication overhead and high energy consumption. This paper applies spectral graph tools as lightweight client selection methods that leverage the graph topology by analyzing the spectral properties of the graph Laplacian over a fixed communication graph. Specifically, we exploit eigenvector embeddings and heat/diffusion kernel similarities to guide each client in selecting only a subset of structurally relevant neighbors, i.e., those that are most beneficial for the convergence of the federation process. This topology aware randomization matches or outperforms uniform neighborhood subsampling and approaches the accuracy of full broadcasting. The largest gains, about $3$ percentage points, emerge under strong data heterogeneity on larger, structurally rich graphs, while the total number of transmitted messages is reduced by $50\%$ compared to naive broadcasting.
