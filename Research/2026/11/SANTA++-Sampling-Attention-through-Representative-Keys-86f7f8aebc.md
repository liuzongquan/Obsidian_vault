---
title: "SANTA++: Sampling Attention through Representative Keys"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.35629"
tags: ["SANTA++", "稀疏注意力", "KV缓存"]
---

# SANTA++: Sampling Attention through Representative Keys

提出免训练随机注意力SANTA++，用代表键采样降低KV读取，在LongBench等保持95-98%分数。

[阅读原文](https://arxiv.org/abs/2609.35629)

## 内容

arXiv:2609.35629v2 Announce Type: replace-cross
Abstract: Attention often concentrates on a small subset of tokens in the context, but which subset matters changes from one query to the next. To exploit this changing structure, we introduce SANTA++, a training-free stochastic attention method that uses representative keys for memory-efficient selection without scanning the entire key-value (KV) cache. Cached keys are organized into teams, and the query scores one representative from each team to decide which teams to sample. We compute exact attention scores within the sampled teams and reweight each team's contribution by the inverse of its inclusion probability. This importance sampling correction estimates attention over the full cache, with a sampling budget that lets us trade memory reads for accuracy. With Qwen2.5-7B-Instruct at 32K context, contiguous SANTA++ at S=1024 retains 95-98% of dense aggregate scores on LongBench v2, HELMET RAG, and RULER using 28-31% logical KV access. On RULER, SANTA++ outperforms Quest across the tested accuracy-access sweep, using 48.7% fewer KV reads at approximately 79% accuracy. It also outperforms MagicPIG at low access. At S=1024, our Triton implementation gives a 1.38x attention-operator speedup over the Flash backend of PyTorch scaled dot-product attention (Flash SDPA) in FP16. At batch eight, full-model decoding is 1.23x faster than dense Flash SDPA with matched INT4 model weights and FP16 KV-cache precision on an RTX 5090 Laptop GPU. Our kernels are available at https://github.com/OPUSLab/santapp-kernel-demo.
