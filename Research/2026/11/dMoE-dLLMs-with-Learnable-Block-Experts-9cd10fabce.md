---
title: "dMoE: dLLMs with Learnable Block Experts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 87
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.30876"
tags: ["dMoE", "扩散语言模型", "块级MoE"]
---

# dMoE: dLLMs with Learnable Block Experts

提出块级MoE框架dMoE，将唯一激活专家数从69.5降至16.6并保留99.55%性能，内存降74%-77%，加速1.36-2.04倍。

[阅读原文](https://arxiv.org/abs/2605.30876)

## 内容

arXiv:2605.30876v3 Announce Type: replace
Abstract: Diffusion Large Language Models (dLLMs) have recently emerged as a promising alternative to autoregressive models, offering competitive performance while naturally supporting parallel decoding. However, as dLLMs are increasingly integrated with Mixture-of-Experts (MoE) architectures to scale model capacity, a fundamental mismatch arises between block parallel decoding and token-level expert selection. Specifically, each dLLM forward pass processes multiple tokens with bidirectional dependencies, whereas conventional MoE layers route each token independently. This mismatch substantially increases the number of uniquely activated experts, making inference increasingly memory-bound. To address this, we propose dMoE, a simple yet effective block-level MoE framework. The central idea of dMoE is to aggregate token-level expert distributions within each block into a unified block-level expert distribution, which is then used to guide block expert routing in a coherent manner. In this way, dMoE substantially reduces the number of uniquely activated experts during inference without sacrificing performance, thereby mitigating the memory-bound bottleneck. Extensive experiments across a variety of benchmarks demonstrate the effectiveness of dMoE. On average, dMoE reduces the number of uniquely activated experts from 69.5 to 16.6 while retaining 99.55% of the original performance. Meanwhile, it reduces memory usage by 74.36% to 76.78% and achieves $1.36\times$ to $2.04\times$ end-to-end latency speedup. Code is available at: https://github.com/fscdc/dMoE.
