---
title: "Contrastive Adversarial Training for Robust Graph Neural Networks under Label Poisoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24685"
tags: ["CoLAT", "标签投毒", "图神经网络"]
---

# Contrastive Adversarial Training for Robust Graph Neural Networks under Label Poisoning

提出对比对抗训练框架CoLAT，用对比嵌入识别标签与结构不一致节点，抵御图上的标签投毒攻击。

[阅读原文](https://arxiv.org/abs/2610.24685)

## 内容

arXiv:2610.24685v1 Announce Type: cross
Abstract: Graph Neural Networks (GNNs) are effective for modeling relational data but are vulnerable to label poisoning, where a small number of corrupted training labels can propagate errors across the graph via message passing. Despite this risk, defenses against label poisoning remain underexplored: existing methods are primarily designed for label noise and often rely on robust losses or heuristic data cleaning that fail to distinguish adversarial poisoning from naturally hard examples. In this paper, we propose CoLAT (Contrastive Label-flipping for Adversarial Training), a novel contrastive adversarial training framework tailored for robust node classification on graphs. The core of our approach is a structure-aware detection model that uses contrastive learning to identify label-structure inconsistencies. Unlike prior contrastive methods that focus on representation learning, CoLAT leverages contrastive embeddings to select high-risk nodes that guide adversarial label-flipping during training. This alternating optimization not only performs structure-aware adversarial training but also implicitly sanitizes some corrupted labels, improving robustness against diverse attacks from the literature. Extensive experiments on multiple benchmarks show that CoLAT consistently outperforms existing defenses under various poisoning intensities while scaling efficiently to large graphs.
