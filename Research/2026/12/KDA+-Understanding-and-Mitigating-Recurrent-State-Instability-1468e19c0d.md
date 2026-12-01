---
title: "KDA+: Understanding and Mitigating Recurrent State Instability"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34051"
tags: ["KDA+", "循环状态稳定性", "长上下文"]
---

# KDA+: Understanding and Mitigating Recurrent State Instability

[阅读原文](https://arxiv.org/abs/2611.34051)

## 内容

arXiv:2611.34051v3 Announce Type: replace
Abstract: Linear attention offers an efficient solution for long-sequence modeling via linear complexity and fixed-size recurrent states. Gated DeltaNet-2 (GDN-2) introduces independent channel-wise control over erasure and writing, enhancing state-update expressiveness and in-context retrieval, yet it suffers from training failures during long-context training. We trace these failures to the asymmetry between reading and modification directions during erasure, which yields non-normal erase operators whose directional gains accumulate across tokens, triggering exponential state growth even without new writes. To resolve this, we draw on the symmetric delta update of Kimi Delta Attention (KDA) to develop KDA+, which introduces independent channel-wise erase and write gates while preserving non-expansive state propagation and uses decay-regulated residual writing to preserve flexibility. Theoretically, we establish an $O(\sqrt{T})$ upper bound on recurrent state growth while retaining chunkwise parallel computation. Experiments on 1.6B parameter models show that KDA+ achieves stable training alongside improved long-context retrieval. Compared to GDN-2, it boosts the 128K average RULER score by 6.80 points in the recurrent setting and average accuracy across nine downstream tasks by 0.62 points in the hybrid setting.
