---
title: "One Size Does Not Fit All: Curvature-Aware Adaptive Perturbation for SAM"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20415"
tags: ["CAP-SAM", "SAM", "曲率感知"]
---

# One Size Does Not Fit All: Curvature-Aware Adaptive Perturbation for SAM

提出曲率感知自适应扰动CAP-SAM，依据锐度比动态调节扰动半径，在CIFAR与ImageNet上优于SAM及其变体。

[阅读原文](https://arxiv.org/abs/2610.20415)

## 内容

arXiv:2610.20415v1 Announce Type: cross
Abstract: Poor generalisation in deep neural networks is frequently associated with convergence to sharp minima. Sharpness-Aware Minimisation (SAM) improves generalisation of deep neural networks by minimising a combination of the training loss and the local sharpness of the loss landscape, biasing convergence towards flat minima. However, SAM relies on a fixed perturbation radius $\rho$ that ignores local curvature, leading to inefficient behaviour: the perturbation may be too small to escape poor basins defined by sharp local minima, or too large to allow convergence to solutions with good loss-sharpness tradeoff. We reinterpret $\rho$ as the intensity of the perturbation signal and propose Curvature-Aware Adaptive Perturbation for SAM (CAP-SAM), a geometry-aware method that modulates the perturbation radius based on a sharpness ratio, enabling a more effective search for robust minima on the loss landscape. We prove that CAP-SAM preserves the same convergence rate as standard SAM in non-convex stochastic settings. Extensive experiments indicate that our approach consistently outperforms SAM and its most prominent variants across diverse network architectures on CIFAR-10, CIFAR-100, and ImageNet.
