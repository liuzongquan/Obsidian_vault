---
title: "Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34051"
tags: ["GDN-2", "循环状态稳定", "长上下文"]
---

# Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability

定位Gated DeltaNet-2长文本训练失败源于非对称擦除，Stable GDN-2使128K RULER提升6.80分。

[阅读原文](https://arxiv.org/abs/2611.34051)

## 内容

arXiv:2611.34051v2 Announce Type: replace
Abstract: Linear attention offers an efficient solution for long-sequence modeling via linear complexity and fixed-size recurrent states. Gated DeltaNet-2 (GDN-2) introduces independent channel-wise control over erasure and writing, enhancing state-update expressiveness and in-context retrieval, yet it suffers from training failures during long-context training. We trace these failures to the asymmetry between reading and modification directions during erasure, which yields non-normal erase operators whose directional gains accumulate across tokens, triggering exponential state growth even without new writes. To resolve this, we propose Stable GDN-2, employing symmetric erasure to ensure non-expansive state propagation and decay-regulated residual writing to preserve writing flexibility. Theoretically, we establish an $O(\sqrt{T})$ upper bound on recurrent state growth while retaining chunkwise parallel computation. Experiments on ~1.6B parameter models show that Stable GDN-2 achieves stable training alongside improved long-context retrieval. Compared to GDN-2, it boosts the 128K average RULER score by 6.80 points in the recurrent setting and average accuracy across nine downstream tasks by 0.62 points in the hybrid setting.
