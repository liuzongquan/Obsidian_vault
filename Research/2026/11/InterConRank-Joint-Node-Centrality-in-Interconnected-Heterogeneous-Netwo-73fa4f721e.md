---
title: "InterConRank: Joint Node Centrality in Interconnected Heterogeneous Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34763"
tags: ["InterConRank", "异质网络", "节点中心性"]
---

# InterConRank: Joint Node Centrality in Interconnected Heterogeneous Networks

论文提出InterConRank，在互联异质网络各层联合计算节点中心性，并在四个学术网络验证收敛与相关性。

[阅读原文](https://arxiv.org/abs/2611.34763)

## 内容

arXiv:2611.34763v1 Announce Type: cross
Abstract: Two nodes with identical connections within their own layer can differ in importance if their neighbors in another layer occupy different positions in the network. We introduce InterConRank, a centrality algorithm that computes a separate node ranking for each layer of an interconnected network. Directed dependencies specify which layers supply scores to each receiving layer. InterConRank normalizes each type of link separately and updates all layers together, so a score can cross into a layer in one iteration and propagate along its internal links in the next. We prove convergence of this joint update and evaluate the resulting rankings on four scholarly networks. On all four networks, InterConRank gives the highest rank correlations with both h-index and total citations for nodes in the collaboration layer.
