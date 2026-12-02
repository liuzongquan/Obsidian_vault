---
title: "Cost-Sensitive Neighborhood Aggregation for Heterophilous Graphs: When Does Per-Edge Routing Help?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.24291"
tags: ["CSNA", "异质图", "消息传递"]
---

# Cost-Sensitive Neighborhood Aggregation for Heterophilous Graphs: When Does Per-Edge Routing Help?

提出代价敏感邻域聚合CSNA，分析异质图中逐边路由何时有用，并在六个基准上与GCN比较。

[阅读原文](https://arxiv.org/abs/2603.24291)

## 内容

arXiv:2603.24291v3 Announce Type: replace-cross
Abstract: Message-passing graph neural networks (GNNs) aggregate the features of neighboring nodes, which can hurt under heterophily, i.e., when connected nodes tend to differ in label. We distinguish two heterophily regimes, namely adversarial, where cross-class edges dilute the class signal and harm classification, and informative, where the heterophilous structure itself carries useful signal. We ask when it helps to process the message of each edge individually (per-edge routing), and when it suffices to treat all edges alike. To study this question, we introduce Cost-Sensitive Neighborhood Aggregation (CSNA), a GNN layer that computes the distance between the endpoints of each edge in a learned projection. It uses this distance to weight each message in two channels with independent transformations, for likely same-class and likely cross-class neighbors. Under a contextual stochastic block model, we show that mean aggregation can reverse the direction of the difference between the class means under heterophily, and that weighting same-class edges sufficiently more than cross-class edges preserves it. On six benchmarks, under a common tuning protocol, CSNA is within 0.5 percentage points of the most accurate method on two of the four adversarial-heterophily datasets and 4 to 5 points below it on the other two. On the two informative-heterophily datasets, it is about 13 and 16 points below a standard graph convolutional network (GCN). The learned distance separates same-class from cross-class edges only weakly (an AUC of 0.52 to 0.73), with no consistent difference between the regimes. Thus, on these benchmarks, we find no evidence that per-edge routing in this form adds value over uniform channels. Code is available at https://github.com/eyal-weiss/CSNA-public.
