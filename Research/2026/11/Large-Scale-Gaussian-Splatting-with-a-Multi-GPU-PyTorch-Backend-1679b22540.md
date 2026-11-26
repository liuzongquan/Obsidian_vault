---
title: "Large-Scale Gaussian Splatting with a Multi-GPU PyTorch Backend"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.11390"
tags: ["高斯泼溅", "多GPU", "十亿splat"]
---

# Large-Scale Gaussian Splatting with a Multi-GPU PyTorch Backend

提出多GPU高斯泼溅PyTorch后端，借助CUDA统一内存按算子分片，实现超10亿高斯、街道级细节的城市级重建。

[阅读原文](https://arxiv.org/abs/2606.11390)

## 内容

arXiv:2606.11390v2 Announce Type: replace
Abstract: Gaussian splatting methods have become increasingly popular for neural reconstruction of the real world. However, they are often limited in scale and resolution due to compute and memory constraints. We present a multi-GPU Gaussian splatting approach that scales reconstruction to higher resolutions and larger scenes while abstracting away the code complexity typically associated with distributing a model. We demonstrate city-scale reconstructions with street-level detail consisting of over 1 billion Gaussian splats. To accomplish this, we propose a PyTorch backend that distributes parameters and operators across GPUs via CUDA unified memory, with optional NVLink support. Because distribution occurs at the operator level, the model code requires no explicit cross-device communication. More broadly, the backend exposes multiple GPUs as an aggregate asynchronous PyTorch device and supports a broad set of PyTorch operators enabling the distribution of general PyTorch workloads.
