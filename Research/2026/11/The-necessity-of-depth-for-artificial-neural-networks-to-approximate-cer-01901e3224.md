---
title: "The necessity of depth for artificial neural networks to approximate certain classes of smooth and bounded functions without the curse of dimensionality"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2301.08284"
tags: ["ReLU网络", "深度必要性", "维度灾难"]
---

# The necessity of depth for artificial neural networks to approximate certain classes of smooth and bounded functions without the curse of dimensionality

证明浅层或固定深度ReLU网络逼近乘积类函数需参数随维度指数增长，足够深网络可避免维度灾难。

[阅读原文](https://arxiv.org/abs/2301.08284)

## 内容

arXiv:2301.08284v2 Announce Type: replace-cross
Abstract: In this article we study high-dimensional approximation capacities of shallow and deep artificial neural networks (ANNs) with the rectified linear unit (ReLU) activation. In particular, it is a key contribution of this work to reveal that for all $a\in\mathbb{R}$, $b\in(a,\infty)$ with $\max\{\lvert a\rvert,\lvert b\rvert\}>1$ we have that the functions $[a,b]^d\ni x=(x\_1,\ldots,x\_d)\mapsto\prod\_{i=1}^d x\_i\in\mathbb{R}$ for $d\in\mathbb{N}=\{1,2,3,\ldots\}$ as well as the functions $[a,b]^d\ni x=(x\_1,\ldots,x\_d)\mapsto\sin(\prod\_{i=1}^d x\_i)\in\mathbb{R}$ for $d\in\mathbb{N}$ can neither be approximated without the curse of dimensionality by means of shallow ANNs nor insufficiently deep ANNs with ReLU activation but can be approximated without the curse of dimensionality by sufficiently deep ANNs with ReLU activation. More specifically, we prove that in the case of shallow ReLU ANNs or deep ReLU ANNs with a fixed number of hidden layers we have that the number of ANN parameters must grow at least exponentially in the dimension $d\in\mathbb{N}$ while in the case of deep ReLU ANNs with the number of hidden layers growing in the dimension $d\in\mathbb{N}$ we have that the number of scalar real parameters of the approximating ANNs grows at most polynomially in both the inverse of the prescribed approximation accuracy $\varepsilon>0$ and the dimension $d\in\mathbb{N}$, even if the absolute values of the ANN parameters are assumed to be uniformly bounded by $1$.
