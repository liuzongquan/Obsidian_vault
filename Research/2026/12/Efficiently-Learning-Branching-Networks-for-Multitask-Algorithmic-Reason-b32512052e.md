---
title: "Efficiently Learning Branching Networks for Multitask Algorithmic Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.01113"
tags: ["分支网络", "多任务推理", "CLRS"]
---

# Efficiently Learning Branching Networks for Multitask Algorithmic Reasoning

提出分支神经网络，用凸松弛搜索任务树状划分，CLRS上超越GNN 3.7%并降运行时间48%。

[阅读原文](https://arxiv.org/abs/2512.01113)

## 内容

arXiv:2512.01113v3 Announce Type: replace-cross
Abstract: Algorithmic reasoning---the ability to perform step-by-step logical inference---is a synthetic benchmark for evaluating multi-step reasoning abilities, designed for graph neural networks and also for transformer models. Prior work has evaluated reasoning for executing a single algorithmic task, whereas a more desirable objective is to perform multiple algorithmic reasoning tasks simultaneously. We start by noting that this is inherently difficult due to differences arising from the execution traces of the algorithms (such as depth- vs. breadth-first search), which cause interference when they are trained together.
In this paper, we introduce branching neural networks, a new architecture for multitask algorithmic reasoning. The main idea is to search for a recursive tree-structured partition of $n$ algorithmic tasks into a $k$-ary tree (divided into $L$ layers). Naive search requires $O(k^{nL})$ complexity; we develop an algorithm that reduces this to $O(nL)$ by solving a convex relaxation at each layer to approximate an optimal partition. Our approach clusters these tasks using gradient-based affinity and can be used on top of any base model.
We validate our approach on algorithmic reasoning benchmarks and extensions with text descriptions. We show that gradient-based affinity scores help estimate true performance with less than 5% error, measured across eight architectures with up to 34 billion parameters. On the CLRS benchmark, our approach outperforms existing graph neural networks by 3.7% and baselines by 1.2%, while reducing runtime by 48% and memory usage by 26%. The learned branching structure shows a hierarchical clustering of related algorithms. On three text-based graph reasoning benchmarks, our approach improves over baseline methods by 3.2%. Finally, on a graph with 21 million edges and 500 labelings, we show a 28% accuracy gain and 4.5$times$ runtime reduction.
