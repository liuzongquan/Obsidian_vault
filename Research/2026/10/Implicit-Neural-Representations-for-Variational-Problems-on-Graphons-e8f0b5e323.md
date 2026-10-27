---
title: "Implicit Neural Representations for Variational Problems on Graphons"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32147"
tags: ["Graphon", "隐式神经表示", "极值图论"]
---

# Implicit Neural Representations for Variational Problems on Graphons

用隐式神经网络表示graphon并用梯度下降求解变分问题，重新发现已知最优graphon并提出新候选结构。

[阅读原文](https://arxiv.org/abs/2610.32147)

## 内容

arXiv:2610.32147v1 Announce Type: cross
Abstract: We propose a neural exploratory framework for variational problems over graphons, i.e., symmetric measurable functions $[0,1]^2 \to [0,1]$, that arise as limits of dense graph sequences. Such problems are central to two parts of the mathematical literature: extremal graph theory, which studies graph parameter optimisation under given restrictions, often for those graphs with a large number of vertices, and the large deviation theory of dense random graphs, which characterises the structure of rare events through constrained graphon optimisation. We represent graphons by implicit neural networks and optimise graphon objectives by gradient descent. Our design combines three ingredients: a multi-scale sinusoidal residual architecture biased toward sharp, step-like graphons; an embedded solver that enforces a single empirical density constraint and is differentiated by implicit differentiation; and symmetry-aware Monte Carlo estimators. On generalised Tur\'an problems that previously required substantial human effort, our framework rediscovers known optimal graphons without human intervention. Applied to open instances, it produces candidate optima, including a previously unreported family of extremal structures. Applied to the variational problems from the large deviation theory of Erd\H{o}s--R\'enyi random graphs, the framework produces new candidate optimal graphons across both upper- and lower-tail regimes for multiple pattern graphs; for the case of the triangle graph and the upper-tail regime, these candidates improve upon the best-known reference construction of Lubetzky and Zhao. The structures found by our framework have also led to new theorems on the optimal graphons for both families of problems.
