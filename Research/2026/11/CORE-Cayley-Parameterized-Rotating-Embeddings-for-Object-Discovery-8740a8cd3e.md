---
title: "CORE: Cayley-Parameterized Rotating Embeddings for Object Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36056"
tags: ["CORE", "旋转特征", "目标发现"]
---

# CORE: Cayley-Parameterized Rotating Embeddings for Object Discovery

提出CORE用Cayley参数化正交旋转替换加性偏置，改进无监督目标发现。

[阅读原文](https://arxiv.org/abs/2611.36056)

## 内容

arXiv:2611.36056v1 Announce Type: cross
Abstract: Inspired by the brain's use of neural synchrony for object binding, synchrony-based neural networks provide a promising framework for Object-Centric Learning (OCL). Recent architectures such as Rotating Features (RF) extend synchrony-based representations beyond 2D complex-valued activations by modeling features as \(n\)-dimensional vectors on a hypersphere. However, RF induces phase shifts through additive latent biases. From a geometric perspective, these biases correspond to translations in feature space, which can alter feature magnitudes and entangle phase-based object affiliation with magnitude-based semantic strength. We propose CORE (Cayley-Orthogonal Rotating Embeddings), a geometry-preserving extension of RF that replaces additive biases with learned orthogonal transformations along the rotation dimension. CORE uses a rank-2 Cayley parameterization to learn per-channel phase updates that preserve feature norms. By rotating features directly in the rotation space, CORE enables object-affiliation updates without altering semantic magnitude, providing a principled orthogonal mechanism for unsupervised object discovery. Evaluations on both synthetic and real-image datasets validate the effectiveness of this approach.
