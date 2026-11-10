---
title: "Stable Unsupervised Continual Chunking with Sheaf SyncMap"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.25143"
tags: ["SyncMap", "持续分块", "层束正则"]
---

# Stable Unsupervised Continual Chunking with Sheaf SyncMap

提出层束正则化稳定无监督持续分块，在多数CGCP图上取得最高NMI并适应分布变化。

[阅读原文](https://arxiv.org/abs/2609.25143)

## 内容

arXiv:2609.25143v2 Announce Type: replace-cross
Abstract: Unsupervised Continual chunking is a fundamental problem in machine learning and neuroscience, where the goal is to identify groups of states that frequently co-occur in temporal sequences. A key challenge is to form accurate chunks while maintaining their stability over time. In this work, we propose sheaf regularization to reduce local inconsistencies in Decentralized SyncMap, a self-organizing system, and thereby stabilize its chunking dynamics. We introduce a radial sheaf structure that penalizes distance-dependent radial motion between pairs of variables. Experimental results show that the proposed method achieves the highest normalized mutual information (NMI) among the evaluated SyncMap variants on 12 of 18 probabilistic Continual General Chunking Problem (CGCP) graphs with two-state memory and on 17 of 18 graphs with dynamic memory. In the sequential adaptation experiment, Sheaf SyncMap also achieves high NMI after shifts in the input distribution, indicating that it can adapt to new knowledge while avoiding the negative transfer commonly observed in modern machine learning systems such as neural networks.
