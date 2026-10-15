---
title: "Neural Bayesian Networks for Modular and Scalable Decision-Making Under Uncertainty"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16902"
tags: ["神经贝叶斯网络", "NBN库", "GPU推断"]
---

# Neural Bayesian Networks for Modular and Scalable Decision-Making Under Uncertainty

提出神经贝叶斯网络，将条件机制变为可微分张量机制，并发布PyTorch库NBN，大规模网络推断快两个数量级。

[阅读原文](https://arxiv.org/abs/2610.16902)

## 内容

arXiv:2610.16902v1 Announce Type: new
Abstract: Bayesian Networks (BNs) are established tools for letting agents reason under uncertainty in sequential decision-making. They split a joint distribution into local conditional mechanisms arranged on a directed acyclic graph, which makes them modular, interpretable, and ready to perform probabilistic inference. Their classical formulation, however, has limitations in both expressiveness and scale: each conditional is usually stored as a table or a linear-Gaussian form, and inference evaluates the graph one node and one query at a time.
In this paper we introduce Neural Bayesian Networks (NBNs), in which each conditional is a differentiable, tensor-valued mechanism, while the graph and its factorization are unchanged. NBNs retain the modularity and local mechanisms of BNs, can represent any learnable conditional distribution, and run natively on GPUs. We also release NBN, a PyTorch-based library for learning and inference in NBNs, together with a public benchmark. Our evaluation shows gains in both expressiveness and scale: NBNs fit distributions that classical BN libraries struggle to represent, and on large networks and large batches of queries they run two orders of magnitude faster thanks to GPU parallelization. NBN is available at https://github.com/Giovannibriglia/NeuralBayesianNetworks.
