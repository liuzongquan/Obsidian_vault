---
title: "dKV Forcing: Separating Generation and Memory Representations through a Differentiable KV Cache"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01648"
tags: ["dKV Forcing", "KV缓存", "视频生成"]
---

# dKV Forcing: Separating Generation and Memory Representations through a Differentiable KV Cache

提出dKV Forcing可微KV缓存，将记忆写入与生成表示分离，以7%更新开销提升长视频生成质量。

[阅读原文](https://arxiv.org/abs/2611.01648)

## 内容

arXiv:2611.01648v1 Announce Type: cross
Abstract: A causal video generator produces two key--value (KV) states for every segment: the KV it uses while denoising that segment, and the KV it writes into the cache for later segments to read. In a pretrained generator the two already differ substantially, later segments attend to them differently, and replacing the written KV with the generation KV degrades the continuation. We propose dKV Forcing (dKV denotes differentiable KV) to learn a dedicated memory representation from its future use: a writer-specific low-rank residual on the shared backbone separates memory writing from generation and is trained through the future reads of what it writes. Learning a write from its future use needs gradients through the cache, which the mutable cache in common use cannot provide. dKV Forcing replaces the training-time cache by persistent differentiable pages with local rematerialization and, in one temporal traversal, computes exactly the gradient that a two-pass reconstruction of the same objective computes. One traversal computes the full memory gradient at $7\%$ generator-update overhead over detached-write training, with $28\%$ less resident memory and $20.8\%$ shorter training cycles than the two-pass reconstruction. Over Self Gradient Forcing (SGF), the same objective trained with the same traversal, writer adaptation raises VBench-Long aesthetic quality by $6.6$ points at 60\,s and $8.5$ points at 240\,s with the highest subject and background consistency, and rollout dropout of the residual keeps most of this gain while restoring the motion of training without write gradients.
