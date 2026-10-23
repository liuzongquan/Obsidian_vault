---
title: "MoEZip: Routing-Aware KV Cache Compression for Sparse Mixture-of-Experts LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30206"
tags: ["MoEZip", "KV缓存压缩", "路由感知"]
---

# MoEZip: Routing-Aware KV Cache Compression for Sparse Mixture-of-Experts LLMs

提出面向MoE的路由感知KV缓存压缩，用路由分布Fisher信息衡量敏感性，10%保留率下LongBench与RULER平均提升24和20点。

[阅读原文](https://arxiv.org/abs/2610.30206)

## 内容

arXiv:2610.30206v1 Announce Type: cross
Abstract: Mixture-of-Experts (MoE) language models scale model capacity efficiently by activating a small subset of parameters per token. However, in long-context inference, memory remains a major bottleneck because the KV cache grows linearly with sequence length. Existing KV cache compression methods reduce this cost for dense transformers, but overlook a problem specific to MoE: KV eviction can change which experts are selected during answer generation, degrading the generation quality. We propose MoEZip, a routing-aware KV cache compression for sparse MoE language models. To estimate the sensitivity of expert routing to perturbation, we propose a novel metric based on the Fisher information matrix of routing distributions. MoEZip combines this metric with attention weights for routing-aware scoring of contexts. Finally, we compose a complementary scoring system that combines eviction methods for dense and sparse-MoE architectures. Experiments show that MoEZip achieves robust performance under aggressive cache compression on various benchmarks. At a KV retention ratio of 10\%, MoEZip improves over the SoTA baseline by +24 and +20 points on average on LongBench and RULER, corresponding to 2.3$\times$ and 4.9$\times$ higher scores, respectively.
