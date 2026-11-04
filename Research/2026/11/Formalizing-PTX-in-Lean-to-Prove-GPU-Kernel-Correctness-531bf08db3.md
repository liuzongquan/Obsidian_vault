---
title: "Formalizing PTX in Lean to Prove GPU Kernel Correctness"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04447"
tags: ["PTX", "Lean", "GPU内核验证"]
---

# Formalizing PTX in Lean to Prove GPU Kernel Correctness

在Lean中形式化PTX，并证明WGMMA GEMM、FlashAttention和MoE流水线简单实现的正确性。

[阅读原文](https://arxiv.org/abs/2611.04447)

## 内容

arXiv:2611.04447v1 Announce Type: new
Abstract: We present an approach to mathematically formalizing PTX, an approach that allows modeling and reasoning about patterns common in GPU kernels for Deep Learning, including acquire-release, tensor cores, proxies, async operations, multi-kernel pipelines and data-dependent control flow. We implement it in Lean and use it to prove the correctness of simple implementations of a WGMMA GEMM kernel, FlashAttention, and a 3-kernel MoE pipeline.
