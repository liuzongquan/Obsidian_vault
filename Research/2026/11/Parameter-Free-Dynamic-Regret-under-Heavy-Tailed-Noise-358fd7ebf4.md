---
title: "Parameter-Free Dynamic Regret under Heavy-Tailed Noise"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.27073"
tags: ["动态遗憾", "重尾噪声", "在线优化"]
---

# Parameter-Free Dynamic Regret under Heavy-Tailed Noise

研究重尾噪声下在线凸优化的参数无关动态遗憾，给出匹配上下界与自适应重启算法。

[阅读原文](https://arxiv.org/abs/2607.27073)

## 内容

arXiv:2607.27073v4 Announce Type: replace-cross
Abstract: We study online convex optimization on a compact convex domain of diameter $D$ in which the learner observes, at each round, one stochastic subgradient and no loss values. The observations are conditionally unbiased, and the noise has an unconditional $p$-th moment at most $\sigma^p$ for an unknown $p\in(1,2]$; for $p<2$ its variance may be infinite. For a comparator sequence of path length $P\_T$ we write $\Lambda\_T=1+P\_T/D$, and we show that the minimax expected dynamic regret is, up to numerical constants, \[ \min\Bigl\{GD\sqrt{T\Lambda\_T}+\sigma DT^{1/p}\Lambda\_T^{(p-1)/p},\ GDT\Bigr\}, \] where $G$ bounds the subgradients. The lower bound holds on every compact convex domain of positive diameter. An algorithm that combines AdaGrad learners restarted at different frequencies through exponential weights with a data-dependent learning rate attains this rate for each fixed $p>1$, without knowing $G$, $\sigma$, $p$, or $P\_T$: the constant of the first term is numerical, the constant of the second is $O(1+\log(p/(p-1)))$, and no logarithmic factor of $T$ appears. The analysis bounds the gradient energy separately on each restart block, which gives the exponent $(p-1)/p$ of $\Lambda\_T$ in the noise term; a bound over the whole horizon gives the exponent $1/2$. Running the algorithm on epochs of doubling length removes the need to know $T$ at the cost of a factor $2+\sqrt2$. The appendices give a high-probability version and a synthetic study.
