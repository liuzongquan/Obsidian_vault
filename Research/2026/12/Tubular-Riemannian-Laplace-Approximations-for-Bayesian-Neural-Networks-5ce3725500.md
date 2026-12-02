---
title: "Tubular Riemannian Laplace Approximations for Bayesian Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.24381"
tags: ["TRL", "拉普拉斯近似", "贝叶斯神经网络"]
---

# Tubular Riemannian Laplace Approximations for Bayesian Neural Networks

提出管状黎曼拉普拉斯近似TRL，以1/5训练成本达到接近深度集成的校准表现。

[阅读原文](https://arxiv.org/abs/2512.24381)

## 内容

arXiv:2512.24381v3 Announce Type: replace-cross
Abstract: Laplace approximations are among the simplest and most practical methods for approximate Bayesian inference in neural networks, yet their Euclidean formulation struggles with the highly anisotropic, curved loss surfaces and large symmetry groups that characterize modern deep models. Recent work has proposed Riemannian and geometric Gaussian approximations to adapt to this structure. Building on these ideas, we introduce the Tubular Riemannian Laplace (TRL) approximation. TRL explicitly models the posterior as a probabilistic tube that follows a low-loss valley induced by functional symmetries, using a Fisher/Gauss-Newton metric to separate prior-dominated tangential uncertainty from data-dominated transverse uncertainty. We interpret TRL as a scalable reparametrised Gaussian approximation that utilizes implicit curvature estimates to operate in high-dimensional parameter spaces. Our empirical evaluation on ResNet-18 (CIFAR-10 and CIFAR-100) demonstrates that TRL achieves excellent calibration, matching or exceeding the reliability of Deep Ensembles (in terms of ECE) while requiring only a fraction (1/5) of the training cost. TRL effectively bridges the gap between single-model efficiency and ensemble-grade reliability.
