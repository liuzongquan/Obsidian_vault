---
title: "SVarM: Linear Support Varifold Machines for Classification and Regression on Geometric Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.01189"
tags: ["SVarM", "变分流形", "形状分类"]
---

# SVarM: Linear Support Varifold Machines for Classification and Regression on Geometric Data

提出SVarM，以varifold表示形状并在其无穷维空间构建线性支持向量式分类回归模型，参数更少且性能接近现有方法。

[阅读原文](https://arxiv.org/abs/2506.01189)

## 内容

arXiv:2506.01189v3 Announce Type: replace
Abstract: Despite progress in the rapidly developing field of geometric deep learning, performing statistical analysis on geometric data--where each observation is a shape such as a curve, graph, or surface--remains challenging due to the non-Euclidean nature of shape spaces, which are defined as equivalence classes under invariance groups. Building machine learning frameworks that incorporate such invariances, notably to shape parametrization, is often crucial to ensure generalizability of the trained models to new observations. This work proposes \textit{SVarM} to exploit varifold representations of shapes as measures and their duality with test functions $h:\mathbb{R}^n \times S^{n-1} \rightarrow \mathbb{R}$. This method provides a general framework akin to linear support vector machines but operating instead over the infinite-dimensional space of varifolds. We develop classification and regression models on shape datasets by introducing a neural network-based representation of the trainable test function $h$. This approach demonstrates strong performance and robustness across various shape graph and surface datasets, achieving results comparable to state-of-the-art methods while significantly reducing the number of trainable parameters.
