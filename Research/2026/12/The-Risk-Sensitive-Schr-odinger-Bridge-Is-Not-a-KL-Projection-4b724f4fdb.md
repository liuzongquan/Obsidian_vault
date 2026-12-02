---
title: "The Risk-Sensitive Schr\\\"odinger Bridge: Is Not a KL Projection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.27250"
tags: ["薛定谔桥", "风险敏感", "KL投影"]
---

# The Risk-Sensitive Schr\"odinger Bridge: Is Not a KL Projection

证明风险敏感薛定谔桥值无法表示为对固定路径测度的约束KL最小化，并以闭式高斯桥给出θ/2的热方程违背量。

[阅读原文](https://arxiv.org/abs/2609.27250)

## 内容

arXiv:2609.27250v2 Announce Type: replace-cross
Abstract: The Schr\"odinger bridge owes its computational power to a single structural
fact: by Girsanov's theorem the controlled problem is a Kullback--Leibler (KL)
projection onto a fixed reference measure, solvable by alternating projections.
This letter shows that the fact does not survive risk sensitivity. When the
expected path cost is replaced by the entropic risk measure and both endpoint
marginals are kept as hard constraints, the resulting fixed-point
bridge value $J\_\theta$ (the soft-problem value at the multiplier that enforces the terminal constraint) admits no representation as a constrained KL minimum against any fixed path-space
reference with a regular endpoint law (a class strictly larger than the
uniformly elliptic diffusion references: no Markov property is required),
even allowing \rev{a constant rescaling of the divergence and} an additive
normalisation depending on the initial marginal. Moreover, no single
reference generates the one-parameter family in the risk parameter. The obstruction is
computed in closed form: the Gaussian bridge value violates, by exactly
$\theta/2$, a heat equation that any Gaussian smoothing of a fixed endpoint
density must obey. In place of the projection, the theory rests on a
terminal-multiplier fixed point and an asymmetric factorisation penalising the score energy
of the backward factor.
