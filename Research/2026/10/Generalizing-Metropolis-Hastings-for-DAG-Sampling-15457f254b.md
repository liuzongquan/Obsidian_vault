---
title: "Generalizing Metropolis-Hastings for DAG Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30291"
tags: ["DAG采样", "MCMC", "贝叶斯网络"]
---

# Generalizing Metropolis-Hastings for DAG Sampling

提出duet采样推广Metropolis-Hastings，同时重采多节点父节点，提升贝叶斯网络DAG后验采样混合效率。

[阅读原文](https://arxiv.org/abs/2610.30291)

## 内容

arXiv:2610.30291v1 Announce Type: cross
Abstract: A fundamental challenge in Bayesian network structure learning lies in efficiently approximating the posterior distribution of directed acyclic graphs (DAGs). For large, high-dimensional datasets, the task remains beyond the capabilities of current methods. This work advances Markov chain Monte Carlo algorithms by introducing novel moves that simultaneously resample the parents for multiple nodes of the DAG. At the core of these moves is duet sampling, a new generalization of the Metropolis-Hastings algorithm that selects two proposal distributions from a pool at each iteration. One is used for generating a candidate state of the Markov chain and another for evaluating the return to the current state; both are ingredients of an appropriately crafted acceptance criterion. Pairing different proposal distributions provides additional freedom and enables constructing Markov chains that mix more efficiently than their basic Metropolis-Hastings counterparts, at no additional computational cost. Experiments show that our new moves, both individually and in combination, outperform the previous state of the art, which relies on a more restrictive pool of moves. This advantage persists even when letting the previous methods leverage duet sampling to enhance their performance.
