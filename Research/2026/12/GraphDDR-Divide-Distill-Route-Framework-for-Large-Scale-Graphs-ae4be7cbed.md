---
title: "GraphDDR: Divide-Distill-Route Framework for Large-Scale Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05204"
tags: ["GraphDDR", "图神经网络", "稀疏路由"]
---

# GraphDDR: Divide-Distill-Route Framework for Large-Scale Graphs

提出GraphDDR划分-蒸馏-路由框架，按结构模式分区训练GNN教师并蒸馏为专家，降低大规模图训练成本。

[阅读原文](https://arxiv.org/abs/2612.05204)

## 内容

arXiv:2612.05204v1 Announce Type: cross
Abstract: Training graph neural networks (GNNs) on web-scale graphs remains challenging due to both the computational demands of message passing and the structural heterogeneity of large graphs. Existing scalable approaches primarily address computational constraints through neighborhood sampling, propagation precomputation, graph partitioning, or distributed training, while typically optimizing a single model uniformly across structurally diverse regions. To address this limitation, we propose GraphDDR, a modular Divide-Distill-Route framework that integrates structure-aware partitioning, knowledge distillation, and sparse routing for scalable graph learning. In the Divide stage, GraphDDR introduces Structure-Regime Partitioning (SRP), which groups regions with similar connectivity patterns into balanced, locality-preserving partitions for parallel GNN teacher training. In the Distill stage, teachers within each structural regime are consolidated into a student expert through Upper Confidence Bound (UCB)-guided multi-teacher distillation, which adaptively selects informative supervision at low computational cost. Finally, the Route stage uses a lightweight sparse router to select relevant experts based on node features and connectivity information from a compact inter-partition graph, capturing cross-partition context without full-graph message passing. This decoupled design supports evolving real-world graphs by incorporating new experts while updating only the router and task head. Experiments on large-scale node classification and link prediction benchmarks demonstrate that GraphDDR achieves competitive or superior performance while reducing computational cost and memory consumption.
