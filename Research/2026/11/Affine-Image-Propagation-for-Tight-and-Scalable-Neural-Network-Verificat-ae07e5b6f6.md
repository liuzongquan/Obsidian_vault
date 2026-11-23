---
title: "Affine-Image Propagation for Tight and Scalable Neural Network Verification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26978"
tags: ["SDP-CROWN", "L2验证", "边界传播"]
---

# Affine-Image Propagation for Tight and Scalable Neural Network Verification

提出仿射影像SDP-CROWN，用仿射影像约束与对角占优替代稠密半定约束，L2验证精度较现有方法提升17-57.5%。

[阅读原文](https://arxiv.org/abs/2611.26978)

## 内容

arXiv:2611.26978v1 Announce Type: cross
Abstract: While bound propagation methods are highly effective for certifying neural networks against $\ell\_{\infty}$ adversaries, tight and scalable verification for $\ell\_{2}$ adversaries remains a significant open challenge. Existing methods incur geometric loss by enclosing preactivation sets in elementwise intervals or axis-aligned ellipsoids, and functional loss by restricting the linear bounds constructed over those domains. Consequently, tight $\ell\_{2}$ verification is currently restricted to Lipschitz-regularized networks where these approximations are accurate. In this paper, we introduce affine-image SDP-CROWN, a novel bound propagation method that better approximates preactivation domains using affine-image constraints and jointly optimizes the linear bound to adapt to the resulting domain. To bypass the prohibitive computational cost of dense semidefinite constraints required by the affine-image representation, we replace them with scaled diagonal-dominance conditions, allowing a GPU-accelerated implementation. Our method preserves the bound propagation recursion and can be integrated with branch-and-bound. On five MNIST and CIFAR-10 non-Lipschitz-regularized networks, our method improves verified accuracy over state-of-the-art methods by 17% to 57.5%. With branch-and-bound, these improvements increase to between 27% and 63.5%.
