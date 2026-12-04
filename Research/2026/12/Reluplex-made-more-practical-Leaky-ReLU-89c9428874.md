---
title: "Reluplex made more practical: Leaky ReLU"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04451"
tags: ["Leaky-Reluplex", "神经网络验证", "激活函数"]
---

# Reluplex made more practical: Leaky ReLU

将Reluplex扩展为可验证Leaky ReLU网络的Leaky-Reluplex算法，以缓解ReLU死神经元问题，方法贡献有限。

[阅读原文](https://arxiv.org/abs/2612.04451)

## 内容

arXiv:2612.04451v1 Announce Type: cross
Abstract: In recent years, Deep Neural Networks (DNNs) have been experiencing rapid development and have been widely used in various fields. However, while DNNs have shown strong capabilities, their security problems have gradually been exposed. Therefore, the formal guarantee of neural network output is needed. Prior to the appearance of the Reluplex algorithm, the verification of DNNs was always a difficult problem. Reluplex algorithm is specially used to verify DNNs with ReLU activation function. This is an excellent and effective algorithm, but it cannot verify more activation functions. ReLU activation function will bring about "Dead Neuron" problem, and Leaky ReLU activation function can solve this problem, so it is necessary to verify DNNs based on Leaky ReLU activation function. Therefore, we propose the Leaky-Reluplex algorithm, which is based on the Reluplex algorithm. Leaky-Reluplex algorithm can verify DNNs based on Leaky ReLU activation function.
