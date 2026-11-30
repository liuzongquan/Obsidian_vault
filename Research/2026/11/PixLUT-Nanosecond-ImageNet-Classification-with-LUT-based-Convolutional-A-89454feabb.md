---
title: "PixLUT: Nanosecond ImageNet Classification with LUT-based Convolutional Architectures on Pure FPGA Fabric"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36160"
tags: ["PixLUT", "FPGA", "查找表网络"]
---

# PixLUT: Nanosecond ImageNet Classification with LUT-based Convolutional Architectures on Pure FPGA Fabric

提出完全由FPGA原生LUT展开的卷积网络PixLUT，在ImageNet-1k(32x32)上达11.1%且单图延迟59-75纳秒。

[阅读原文](https://arxiv.org/abs/2611.36160)

## 内容

arXiv:2611.36160v1 Announce Type: cross
Abstract: Low-latency, high-throughput vision inference has become increasingly important for real-time applications. FPGAs target this regime. When every neuron is mapped onto the lookup tables (LUTs) that form the FPGA's native logic, a fully unrolled network runs with massive parallelism, nanosecond latency and low power. However, such fully unrolled LUT-based networks have been limited to flat architectures (multilayer perceptrons and tree ensembles over a flattened input) without the spatial understanding that convolutions provide. In this work, we present PixLUT, a convolutional network that is fully unrolled on pure FPGA fabric, with no DSPs, block RAM or multipliers, and trained end to end with differentiable LUT neurons whose inputs are selected through structured sparsity. Averaged over three seeds, PixLUT achieves 74.9% top-1 accuracy on CIFAR-10, 48.6% on CIFAR-100, 27.2% on Tiny ImageNet and 11.1% on ImageNet-1k (32x32), classifying one image per clock at 200-204 MHz with 59-75 ns latency. To the best of our knowledge, this is the first convolutional network built entirely from native FPGA logic and fully unrolled at one image per clock to scale up to ImageNet-1k, routed on a single FPGA.
