---
title: "TropNNC: Structured Neural Network Compression Using Tropical Geometry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2409.03945"
tags: ["TropNNC", "热带几何", "网络压缩"]
---

# TropNNC: Structured Neural Network Compression Using Tropical Geometry

提出热带几何网络压缩框架TropNNC，仅需权重无需训练数据。

[阅读原文](https://arxiv.org/abs/2409.03945)

## 内容

arXiv:2409.03945v4 Announce Type: replace
Abstract: We present TropNNC, a framework for compressing neural networks with linear and convolutional layers and ReLU-type activations using tropical geometry. By representing a network's output as a tropical rational function, TropNNC enables structured compression via reduction of the corresponding tropical polynomials. Our method identifies redundancy via similarity and improves upon the geometric approximation of previous work by adaptively selecting the weights of retained neurons. We relate it to SVD and spectral clustering, and provide insights into network compression beyond the specific setting considered. We provide the tightest known theoretical compression bound, and the first successful application of tropical geometry to convolutional layers. TropNNC requires access only to network weights - no training data - and achieves competitive performance on MNIST, CIFAR, and ImageNet, matching strong baselines such as ThiNet and CUP.
