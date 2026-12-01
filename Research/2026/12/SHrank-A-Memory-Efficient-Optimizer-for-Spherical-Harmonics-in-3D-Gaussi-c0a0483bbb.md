---
title: "SHrank: A Memory-Efficient Optimizer for Spherical Harmonics in 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38391"
tags: ["SHrank", "3DGS", "内存优化"]
---

# SHrank: A Memory-Efficient Optimizer for Spherical Harmonics in 3D Gaussian Splatting

针对球谐函数优化提出省内存优化器，静态内存降3.3倍、大规模训练提速2.5倍且质量与Adam持平。

[阅读原文](https://arxiv.org/abs/2611.38391)

## 内容

arXiv:2611.38391v1 Announce Type: new
Abstract: We propose a memory-efficient optimizer for training 3D Gaussian Splatting that preserves the underlying scene representation and reconstruction quality. We target the memory overhead of Adam when optimizing Spherical Harmonics, which account for a substantial fraction of training memory. By dropping the first moment, pooling the second moment across a Gaussian, and exploiting the low-rank structure of gradients, we achieve a $3.3\times$ reduction in static memory, and a $1.7\times$ reduction in peak memory on standard benchmarks that grows to $2.5\times$ at scale. Our approach also lowers the memory bandwidth for the optimizer, resulting in $2.5\times$ faster training at scale, all while matching the quality of Adam. This allows fitting up to $2.5\times$ more primitives on the same GPU, unlocking large scale scene training with fewer resources. Our optimizer is a drop-in replacement and cleanly integrates into various training systems. In CPU-offloaded training, it can reduce the PCIe traffic by $3.7\times$ and the CPU RAM requirement by $2.6\times$. In multi-GPU training, it reduces the memory per GPU by up to $1.7\times$.
