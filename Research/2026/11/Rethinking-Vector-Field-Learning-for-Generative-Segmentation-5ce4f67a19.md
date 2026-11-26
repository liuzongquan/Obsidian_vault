---
title: "Rethinking Vector Field Learning for Generative Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.19218"
tags: ["向量场", "生成式分割", "流匹配"]
---

# Rethinking Vector Field Learning for Generative Segmentation

从向量场学习角度重塑扩散分割目标，缓解梯度消失与类别分离差。

[阅读原文](https://arxiv.org/abs/2603.19218)

## 内容

arXiv:2603.19218v2 Announce Type: replace
Abstract: Taming diffusion models for generative segmentation has attracted increasing attention. While existing approaches primarily focus on architectural tweaks or training heuristics, there remains a limited understanding of the intrinsic mismatch between continuous flow matching objectives and discrete perception tasks. In this work, we revisit diffusion segmentation from the perspective of vector field learning. We identify two key limitations of the commonly used flow matching objective: gradient vanishing and trajectory traversing, which result in slow convergence and poor class separation. To tackle these issues, we propose a principled vector field reshaping strategy that augments the learned velocity field with a detached distance-aware correction term. This correction introduces both attractive and repulsive interactions, enhancing gradient magnitudes near centroids while preserving the original diffusion training framework. Furthermore, we design a computationally efficient, quasi-random centroid encoding scheme inspired by Kronecker sequences, which integrates seamlessly with an end-to-end pixel neural field framework for pixel-level semantic alignment. Extensive experiments consistently demonstrate significant improvements over vanilla flow matching approaches, substantially narrowing the performance gap between generative segmentation and strong discriminative specialists.
