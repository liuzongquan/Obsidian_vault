---
title: "Distribution Matching Evolutionary Algorithms for Rare Event Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.03833"
tags: ["分布匹配进化算法", "稀有事件采样", "MCMC"]
---

# Distribution Matching Evolutionary Algorithms for Rare Event Sampling

将多种进化算法解释为近似MCMC，提出无需更新权重的分布匹配进化算法DME，在需要大量采样才能求解的问题上样本效率更高。

[阅读原文](https://arxiv.org/abs/2610.03833)

## 内容

arXiv:2610.03833v2 Announce Type: replace-cross
Abstract: A novel discovery is one which is both useful and surprising: a generative model's output is a useful discovery if it has a low probability of being generated (it's surprising) and a high reward (it's useful). Global optimization can directly increase the probability of sampling high rewards but typically requires updating model weights. Such gradient based optimization is expensive and bars using capable closed-source models. Instead, modern search methods for discovery sacrifice the global target, and use evolutionary algorithms with local reward maximizing objectives, permitting the search to focus only on high probability samples. In this paper, we interpret various evolutionary algorithms as approximate Markov Chain Monte Carlo, an optimization-free method to sample from complex distributions. This interpretation allows developing Distribution Matching Evolutionary Algorithms (DME), a class of search methods which sample from a global target distribution without updating weights. Empirically, DME has a higher sample efficiency than existing methods on problems requiring many samples to find a solution.
