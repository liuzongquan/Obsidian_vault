---
title: "What to Cache for Consistent Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04959"
tags: ["SedimentKV", "KV缓存", "长视频生成"]
---

# What to Cache for Consistent Autoregressive Video Generation

SedimentKV提出免训练KV缓存策略保留中段历史，最长240秒生成中提升长时视觉一致性。

[阅读原文](https://arxiv.org/abs/2612.04959)

## 内容

arXiv:2612.04959v1 Announce Type: new
Abstract: In autoregressive video generation, the historical key-value (KV) cache is crucial for long-term visual consistency, yet GPU memory and real-time constraints require it to remain bounded. Between the initial sink and recent window lies middle KV, which spans most of the history during long rollouts yet remains poorly understood, and is typically discarded or selected using online attention or similarity. Through extensive empirical analysis across diverse video generation backbones, we establish that retaining middle KV causally improves long-range consistency and reveal two key findings. (1) Attention to middle KV is broadly distributed rather than concentrated on specific historical frames or prompt-transition boundaries. (2) Middle KV serves as a continuous visual reference whose cached errors also propagate to later frames, so selecting history by similarity to the latest generated state risks reinforcing accumulated visual drift. Based on these findings, we propose SedimentKV, a training-free, content-agnostic KV-cache policy. SedimentKV maintains a bounded KV cache online during unknown-length video rollouts, preserving broad coverage of middle history while favoring earlier visual references with less accumulated drift. Extensive image-to-video and text-to-video evaluations up to 240 seconds across diverse backbones show that SedimentKV consistently improves long-horizon visual consistency while preserving visual quality, motion smoothness, and instruction following.
