---
title: "Predictive Coding Implemented as a Hardware Substrate Computes Gradients faster than Backpropagation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.18066"
tags: ["预测编码", "硬件基底", "梯度计算"]
---

# Predictive Coding Implemented as a Hardware Substrate Computes Gradients faster than Backpropagation

将预测编码实现为数字硬件基底，每神经元一核并行更新，网络更新复杂度由O(n²)降为O(n)。

[阅读原文](https://arxiv.org/abs/2603.18066)

## 内容

arXiv:2603.18066v3 Announce Type: replace-cross
Abstract: Backpropagation has enabled modern deep learning but is difficult to realize as an online, fully distributed hardware system due to global error propagation, separate phases, and centralized memory. Predictive coding is an alternative learning algorithm with similar dynamics to backpropagation that arises from local prediction error dynamics. This paper shows that predictive coding can be instantiated as a discrete time digital hardware substrate, with local memory and computation, no instruction set architecture, and one physical core for each predictive-coding neuron. Each core stores its own activity and weights, communicates with the cores that it's connected to, and performs local gradient updates. By updating neuron cores concurrently, the architecture computes a network update in O(J+K) clock cycles. For dense layers of width n, this is O(n) cycles per update, compared with O(n^2) connection operations processed serially. This result is retained with scaling to larger predictive coding networks, demonstrating a decisive theoretical advantage for predictive coding instantiated in hardware.
