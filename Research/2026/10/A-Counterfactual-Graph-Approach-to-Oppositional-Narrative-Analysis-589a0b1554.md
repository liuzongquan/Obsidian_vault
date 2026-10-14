---
title: "A Counterfactual Graph Approach to Oppositional Narrative Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.06135"
tags: ["对立叙事", "反事实图", "异构图Transformer"]
---

# A Counterfactual Graph Approach to Oppositional Narrative Analysis

提出从叙事抽取实体交互图的模块化框架，用异构图Transformer和反事实蒸馏分类对立叙事，在PAN基准达宏F1 0.93并剪枝75.2%。

[阅读原文](https://arxiv.org/abs/2603.06135)

## 内容

arXiv:2603.06135v3 Announce Type: replace-cross
Abstract: Distinguishing legitimate critical speech from coordinated conspiracy narratives is a pressing challenge for the integrity of the online information ecosystem, yet prevailing approaches rely on labeled entity roles and rigid predefined schemas that fail to capture the diffuse and context-dependent nature of participation in such narratives. We propose a modular framework that extracts an entity-interaction graph directly from narratives and reasons over it for classification, without depending on annotated node-level labels. Our pipeline enumerates candidate entity spans from a domain-adapted BERT encoder and learns a bipartite graph structure, which is then classified with a Heterogeneous Graph Transformer. To make predictions interpretable, we cast the graph as a hypergraph and apply a counterfactual distillation procedure that estimates the Individual Treatment Effect of each node, pruning extraneous entities to recover a minimal predictive subgraph. On the standard PAN Oppositional Narratives benchmark, our model achieves a macro F1-score of 0.93 and an MCC of 0.84, reaching state-of-the-art performance with roughly one-third of the parameters of the next best system, while pruning the graphs by 75.2% on average without altering predictions. Our results demonstrate that graph-based representations coupled with counterfactual inference offer both strong predictive accuracy and transparency into the entities driving conspiratorial discourse.
