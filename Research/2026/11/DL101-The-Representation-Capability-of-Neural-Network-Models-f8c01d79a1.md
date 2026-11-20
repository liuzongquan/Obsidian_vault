---
title: "DL101 The Representation Capability of Neural Network Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24980"
tags: ["万能逼近", "网络深度", "表示能力"]
---

# DL101 The Representation Capability of Neural Network Models

综述神经网络表示能力，从万能逼近定理到深度指数级表达能力，说明深度优于宽度。

[阅读原文](https://arxiv.org/abs/2611.24980)

## 内容

arXiv:2611.24980v1 Announce Type: cross
Abstract: Universal approximation theorems (Cybenko, Funahashi, Hornik & Leshno) provide the mathematical justification for why neural networks are powerful enough to model complex, nonlinear phenomena. Shallow networks can approximate any continuous function on compact sets. Leshno's theorem clarified that non-polynomial activations are necessary for universality, which explains why ReLU, logistic, hyperbolic tangent, and other common activations work (but pure polynomials do not).
However, approximation theorems provide no efficiency, training, nor generalization guarantees. They do not indicate how many neurons are needed for a given accuracy, whether gradient descent will find the right parameters, or whether networks trained on finite data will generalize well.
Barron provided quantitative error bounds for particular function classes (approximation rates for functions with bounded Fourier norm), whereas Mont\'ufar was the first to show that expressivity grows exponentially with depth (in terms of the number of linear regions). Deep networks are strictly more expressive than shallow ones with the same number of parameters. Depth is fundamentally more powerful than width, providing a rigorous mathematical explanation for the use of deep learning models.
