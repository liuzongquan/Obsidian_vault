---
title: "Building a hierarchical exchange into a graph neural network for power flow"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.26603"
tags: ["图神经网络", "潮流计算", "分层交换"]
---

# Building a hierarchical exchange into a graph neural network for power flow

在GENCO中插入两级分层交换模块，Kron零注入映射使新场景误差降低85%，且矩阵FLOPs低于原结构。

[阅读原文](https://arxiv.org/abs/2609.26603)

## 内容

arXiv:2609.26603v4 Announce Type: replace-cross
Abstract: Solving AC power flow couples every bus to the whole network, whereas corrective graph neural networks exchange information only between neighboring buses. We insert a two-level hierarchical exchange into GENCO, replacing two of its twelve corrective layers at lower counted matrix FLOPs. The exchange compresses bus states onto nested sets of anchor buses, mixes them by coarse-graph message passing and global attention, and maps the context back to every bus. Bus-to-anchor weights come from Kron's zero-injection map of the admittance matrix (Kron) or a graph partition (Quotient). Under a 200-epoch multi-grid training across 500-, 2,000-, and 4,917-bus grids, Kron lowers the flat network's error on new scenarios by 85.0% (from 3.24 to 0.49 times a bus-mean reference) and Quotient by 78.2%. Both beat the reference on every training grid and seed, with Kron consistently ahead, while no model beats it on two unseen grids.
