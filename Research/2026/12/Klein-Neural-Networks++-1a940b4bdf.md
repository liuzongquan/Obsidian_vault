---
title: "Klein Neural Networks++"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40824"
tags: ["Klein模型", "双曲神经网络", "GyroBN"]
---

# Klein Neural Networks++

系统构建Klein双曲神经网络闭式算子框架，Klein-ResNet在CIFAR-100上训练快4倍、显存仅三分之一。

[阅读原文](https://arxiv.org/abs/2611.40824)

## 内容

arXiv:2611.40824v1 Announce Type: cross
Abstract: Hyperbolic neural networks (HNNs) have shown significant advantages in representing hierarchical and tree-structured data through their exponential volume growth. However, existing methods rely almost exclusively on the Poincar\'e ball and Lorentz hyperboloid, while the Klein model, another classical representation, has long been unexplored. The Klein model has Euclidean line-segment geodesics and a closed-form Einstein midpoint, which hyperbolic attention already uses and which, like the Lorentzian centroid, avoids the iterative Fr\'echet mean required for batch normalization. In this work, we systematically explore its modeling potential and build a Klein neural network framework of closed-form operators, namely Klein MLR, Klein Busemann MLR, Klein fully connected layer, Klein Busemann fully connected layer, and Klein GyroBN. Klein demonstrates strong training stability under feature clipping and curvature settings where the Poincar\'e and Lorentz reference implementations diverge. The closed-form Einstein midpoint in Klein GyroBN offers a favorable trade-off between computational efficiency and performance against iterative Fr\'echet means. Across image classification and graph node classification, the proposed Klein layers match their Poincar\'e, Lorentz, and PV counterparts. Klein MLR heads further achieve the fastest runtime among hyperbolic counterparts, 1.13-1.20x ahead of the next fastest head. A fully hyperbolic Klein-ResNet trains 4.0x faster than the reference HCNN implementation on CIFAR-100 with a third of its GPU memory.
