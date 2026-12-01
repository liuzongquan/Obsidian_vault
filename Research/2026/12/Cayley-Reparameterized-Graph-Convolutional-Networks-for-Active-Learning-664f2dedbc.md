---
title: "Cayley-Reparameterized Graph Convolutional Networks for Active Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41744"
tags: ["主动学习", "骨架动作识别", "Cayley参数化"]
---

# Cayley-Reparameterized Graph Convolutional Networks for Active Learning

提出Cayley重参数化图卷积网络，将主动学习从池中选择转为潜在空间样本设计，以更少标注取得更高精度。

[阅读原文](https://arxiv.org/abs/2611.41744)

## 内容

arXiv:2611.41744v1 Announce Type: new
Abstract: The efficacy of skeleton-based action recognition is contingent upon the availability of massive, expert-annotated datasets --- a requirement that remains a bottleneck for real-world deployment. While Active Learning (AL) offers a mechanism for label efficiency, traditional pool-based methods are limited by the discrete, often rigid, nature of candidate data selection. This paper introduces an exemplar design framework that shifts the AL paradigm from pool-based selection to the full design of optimal exemplars for annotation. We propose a model that identifies the most informative exemplars as the fixed-point solution to a unified objective function balancing classifier uncertainty and exemplar diversity. To ensure these designed exemplars are valid and in-distribution, we consider a Cayley-reparameterized graph convolutional network (GCN) that yields a mapping between input skeletal data and a latent space. This allows for a more tractable optimization of exemplars in the latent domain and their stable, bijective back-projection to the ambient space. Experiments conducted on standard benchmarks show that our framework significantly outpaces related AL selection strategies, achieving higher accuracy with a very small fraction of the labeling budget.
