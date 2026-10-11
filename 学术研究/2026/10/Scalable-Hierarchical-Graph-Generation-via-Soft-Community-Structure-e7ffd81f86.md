---
title: "Scalable Hierarchical Graph Generation via Soft Community Structure"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12163"
tags: ["Schema", "图生成", "社区结构"]
---

# Scalable Hierarchical Graph Generation via Soft Community Structure

提出Schema，递归分解参考图为软社区层次，分阶段生成大规模属性图，支持千万节点。

[阅读原文](https://arxiv.org/abs/2610.12163)

## 内容

arXiv:2610.12163v1 Announce Type: cross
Abstract: Generating large attributed graphs requires reproducing the topology, generating attributes jointly with the structure, and remaining scalable. Many real-world graphs exist as a single large graph, so a generative model has to generalize from the one graph it is fit on, without independent samples. We present Schema, which recursively decomposes a reference graph into a hierarchy of soft communities, assigning each node a membership distribution. Generation is then split into three stages, each trained independently: (1) synthesizing node attributes conditioned on soft memberships, (2) generating intra-community edges from local structural context, and (3) modeling inter-community connections over bridge nodes whose membership mass is distributed across several communities. No stage forms the full adjacency matrix, and each stage operates on a subgraph bounded by the community size. We also introduce an evaluation protocol that covers structural fidelity, memorization, downstream utility, and scalability. On four real-world attributed graphs, Schema recovers the balance between local and long-range structure more closely than any other model that generates attributes, while reproducing only a small fraction of the reference edges. It retains the downstream accuracy of the reference graph without raising it artificially above that level. Baselines that match its structural fidelity memorize the reference, while those with higher downstream accuracy either exceed the reference accuracy or fail to complete on the larger graphs. We measure scalability on six additional graphs with up to 10 million nodes.
