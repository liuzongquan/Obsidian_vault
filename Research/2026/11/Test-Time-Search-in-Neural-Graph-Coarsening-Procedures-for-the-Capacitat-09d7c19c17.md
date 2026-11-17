---
title: "Test-Time Search in Neural Graph Coarsening Procedures for the Capacitated Vehicle Routing Problem"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.00958"
tags: ["CVRP", "图粗化", "测试时搜索"]
---

# Test-Time Search in Neural Graph Coarsening Procedures for the Capacitated Vehicle Routing Problem

在神经图粗化分离方法中引入随机边选择与粗化历史分区算法，缩小CVRP对偶间隙并首次找到框架容量不等式。

[阅读原文](https://arxiv.org/abs/2510.00958)

## 内容

arXiv:2510.00958v2 Announce Type: replace
Abstract: The identification of valid inequalities, such as the rounded capacity inequalities (RCIs), is a key component of cutting plane methods for the Capacitated Vehicle Routing Problem (CVRP). While a deep learning-based separation method can learn to find high-quality cuts, our analysis reveals that the model produces fewer cuts than expected because it is insufficiently sensitive to generate a diverse set of generated subsets. This paper proposes an alternative: enhancing the performance of a trained model at inference time through a new test-time search with stochasticity. First, we introduce stochastic edge selection into the graph coarsening procedure, replacing the previously proposed greedy approach. Second, we propose the Graph Coarsening History-based Partitioning (GraphCHiP) algorithm, which leverages coarsening history to identify not only RCIs but also, for the first time, the Framed capacity inequalities (FCIs). Experiments on randomly generated CVRP instances demonstrate the effectiveness of our approach in reducing the dual gap compared to the existing neural separation method. Additionally, our method discovers effective FCIs on a specific instance, despite the challenging nature of identifying such cuts.
