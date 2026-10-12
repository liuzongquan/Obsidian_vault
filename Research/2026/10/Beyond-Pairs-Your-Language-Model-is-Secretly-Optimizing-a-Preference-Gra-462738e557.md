---
title: "Beyond Pairs: Your Language Model is Secretly Optimizing a Preference Graph"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.08037"
tags: ["GraphDPO", "偏好图", "对齐"]
---

# Beyond Pairs: Your Language Model is Secretly Optimizing a Preference Graph

提出GraphDPO，将多轮回复排序建模为有向无环偏好图，优化图结构Plackett-Luce目标以提升推理与代码生成。

[阅读原文](https://arxiv.org/abs/2605.08037)

## 内容

arXiv:2605.08037v2 Announce Type: replace-cross
Abstract: Direct Preference Optimization (DPO) aligns language models using pairwise preference comparisons, offering a simple and effective alternative to Reinforcement Learning (RL) from human feedback. However, in many practical settings, training data consists of multiple rollouts per prompt, inducing rich preference structure that pairwise DPO fails to exploit. Collapsing such data into independent pairs discards transitivity, introduces redundant or conflicting supervision, and can lead to unstable optimization. We propose Graph Direct Preference Optimization (GraphDPO), a structured generalization of DPO that operates over directed acyclic preference graphs induced by rollout rankings. GraphDPO encodes dominance relations as edges and optimizes a graph-structured Plackett--Luce-inspired objective that aggregates supervision over dominated neighborhoods, propagating the transitive structure of the input preferences while recovering standard DPO as a special case. GraphDPO naturally handles tied and incomparable responses through an equivalence-class construction: responses with identical preference signals form graph layers, incomparable responses share a layer without an edge, and absent edges contribute zero loss, preventing the spurious gradients that strict total-order objectives incur. Under this layered construction, GraphDPO maintains linear per-prompt complexity via efficient log-sum-exp aggregation. We further incorporate optional ground-truth anchoring by inserting verified solutions as dominant nodes and applying an annealed schedule that stabilizes early training while gradually relaxing oracle supervision. Experiments on reasoning and program synthesis tasks demonstrate superior performance, suggesting that graph-structured preference modeling is a scalable and robust alternative to pairwise and listwise alignment objectives.
