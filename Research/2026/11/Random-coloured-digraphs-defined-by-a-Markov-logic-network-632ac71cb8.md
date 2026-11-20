---
title: "Random coloured digraphs defined by a Markov logic network"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.23715"
tags: ["Markov逻辑网络", "概率图模型", "极限理论"]
---

# Random coloured digraphs defined by a Markov logic network

研究马尔可夫逻辑网络在大域极限下的三种收敛情形，并给出可高效判定的方法。

[阅读原文](https://arxiv.org/abs/2606.23715)

## 内容

arXiv:2606.23715v2 Announce Type: replace-cross
Abstract: A Markov Logic Network (MLN) $M$ is a probabilistic relational model used in Statistical Relational Artificial Intelligence for defining a probability distribution $P\_D^M$ on the set $W\_D$ of possible worlds with domain $D$ for an arbitrary finite domain $D$. An MLN consists of first-order formulas, which we call soft constraints, with associated weights which are nonnegative real numbers. The behaviour of the probability distribution, including the effect of the weights, on different domain sizes is poorly understood. We approach the problem in a systematic way by studying sequences $(P\_n^M(\psi) : n = 1, 2, 3, \ldots)$ where $\psi$ is a first-order sentence and $P\_n^M(\psi)$ is the probability that $\psi$ holds in $W\_D$ where $D = [n] := \{1, \ldots, n\}$. We consider a first-order language that can express a property $P(x)$ and relation $R(x, y)$ and show that all of the following cases can be realized for an MLN $M$ such that each of its soft constraints is a boolean combination of $P(x)$, $P(y)$ and $R(x, y)$ in which both $x$ and $y$ appears: For every first-order sentence $\psi$, $P\_n^M(\psi)$ converges to 0 or 1 as $n\to\infty$. For every first-order sentence $\psi$, $P\_n^M(\psi)$ converges as $n\to\infty$ but not necessarily to 0 or 1. There is a first-order sentence $\psi$ such that $P\_n^M(\psi)$ does not converge as $n\to\infty$. In fact, all three cases can be realized even after fixing the soft constraints and, for any $\varepsilon > 0$, by varying their weights by less than $\varepsilon$. We also show that, given any MLN as described above, we can efficiently determine which case it belongs to by inspecting the MLN. Then we show that if the weights are scaled by $1/n$ then we end up in case~(1) no matter how the weights are chosen.
