---
title: "Attention Sinks as Spectral Spikes: A Mechanism Analysis of Gated Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20403"
tags: ["Attention Sink", "门控注意力", "谱分析"]
---

# Attention Sinks as Spectral Spikes: A Mechanism Analysis of Gated Attention

将注意力汇解释为token协方差中的低秩模式，分析SDPA后门控在前向与反向对汇诱导谱能量的收缩作用。

[阅读原文](https://arxiv.org/abs/2611.20403)

## 内容

arXiv:2611.20403v1 Announce Type: cross
Abstract: Transformer attention exhibits attention sinks, where a small subset of source tokens absorbs disproportionate attention mass across layers. Recent work shows that post-SDPA output gating strongly reduces attention-sink behavior, while separate studies link attention sinks to gradient sinks and massive activations through backward training dynamics. Yet how the same gate affects forward sink structure, backward gradient concentration, and training-time representation signatures remains unclear. We address this gap by formulating attention sinks as sink-induced low-rank modes in token-space covariance, with directions aligned to high-mass attention columns. Under this view, post-SDPA gating acts as a mode-dependent contraction: it attenuates sink-induced spectral energy in the forward pass and locally reduces value-path gradients routed through sink columns in the backward pass. Empirically, random-matrix diagnostics show that gating reduces outlier mass, weakens sink-subspace alignment, and increases effective rank, while backward analyses show active-gate attenuation of first-token value gradients. Training-time diagnostics further show that gating suppresses the co-emergence of attention concentration, value-gradient amplification, and representation dominance.
