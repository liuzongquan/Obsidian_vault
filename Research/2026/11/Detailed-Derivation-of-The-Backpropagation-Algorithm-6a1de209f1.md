---
title: "Detailed Derivation of The Backpropagation Algorithm"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02152"
tags: ["反向传播", "推导教程", "NumPy"]
---

# Detailed Derivation of The Backpropagation Algorithm

逐步推导反向传播四个方程并对应到NumPy实现的教学性文章。

[阅读原文](https://arxiv.org/abs/2611.02152)

## 内容

arXiv:2611.02152v1 Announce Type: new
Abstract: Backpropagation is the standard method for computing the gradients that train neural networks, but it is usually presented in a compact vector form that skips the intermediate steps. This tutorial derives backpropagation step by step for a fully connected feedforward network with sigmoid activations and a squared-error loss. Using a running example with three layers, we first differentiate the error with respect to a single weight by following its path through the network with the chain rule. We then show how summing over all paths leads to the error terms $\delta$ and to the four general backpropagation equations in matrix form. Every term is annotated with its dimensions, so each equation can be checked for consistency. The derivation is then extended to $m$ training examples, where the weight gradients become a single matrix product and the bias term corresponds to broadcasting. It is also extended to mini-batch gradient descent, including why the gradient of a mini-batch estimates the full gradient. Batch and mini-batch training are both given as algorithms. Finally, each equation is linked to the corresponding line of a NumPy implementation trained on the AHDBase dataset of handwritten Arabic digits, and the complete code is included.
