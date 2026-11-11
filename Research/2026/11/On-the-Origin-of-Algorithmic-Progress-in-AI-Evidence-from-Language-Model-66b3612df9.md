---
title: "On the Origin of Algorithmic Progress in AI: Evidence from Language Model Pre-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.21622"
tags: ["算法效率", "预训练", "缩放律"]
---

# On the Origin of Algorithmic Progress in AI: Evidence from Language Model Pre-Training

通过消融与缩放实验发现算法效率提升强烈依赖计算规模，小算力下进展远低于既有估计。

[阅读原文](https://arxiv.org/abs/2511.21622)

## 内容

arXiv:2511.21622v2 Announce Type: replace-cross
Abstract: Algorithms have been estimated to increase AI pretraining FLOP efficiency by a factor of 22,000 between 2012 and 2023 (Ho et al., 2024). Running ablation experiments on key innovations from this time period, we are able to account for less than 10x of these gains at small compute scales. Surveying the broader literature, we estimate that additional innovations not included in our ablations also account for less than 10x, yielding less than 100x efficiency gains total in low-compute regimes. This leads us to conduct scaling experiments, which provide evidence that the efficiency gap can be explained by algorithms with scale-dependent efficiency improvements. In particular, we conduct scaling experiments between LSTMs and Transformers, finding evidence for exponent differences in their compute-optimal scaling law while finding little scaling difference for many other innovations. These experiments demonstrate that, contrary to standard assumptions, an algorithm's efficiency gains are tied to compute scale. Using experimental scaling extrapolations and literature estimates, we can account for the majority of efficiency gains over the same time period. Our results indicate that algorithmic progress at smaller training compute levels has been far slower than previously assumed, and that measures of algorithmic efficiency are strongly reference-dependent.
