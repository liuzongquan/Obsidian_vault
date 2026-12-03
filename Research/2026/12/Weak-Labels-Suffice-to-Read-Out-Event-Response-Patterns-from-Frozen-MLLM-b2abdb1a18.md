---
title: "Weak Labels Suffice to Read Out Event Response Patterns from Frozen MLLM Neurons"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39456"
tags: ["NERVE", "神经元读出", "视频事件定位"]
---

# Weak Labels Suffice to Read Out Event Response Patterns from Frozen MLLM Neurons

提出NERVE，利用冻结MLLM神经元激活的低维事件响应模式，仅用视频级弱标签即可单次前向完成事件定位。

[阅读原文](https://arxiv.org/abs/2611.39456)

## 内容

arXiv:2611.39456v2 Announce Type: replace
Abstract: Video event localization usually has only video-level labels, while events occupy a small fraction of each positive video. Existing methods either iterate on clip pseudo-labels, which accumulates errors, or rely on autoregressive MLLM generation, which is slow and often requires fine-tuning. We find that when events occur, the joint activations of frozen MLLM neurons exhibit low-dimensional event response patterns. After whitening with reference statistics, background dilution rescales but does not rotate the event directions, so video-level labels suffice to recover them. We propose NERVE (NEuron Readout of Video Events), which reads neuron activations in a single forward pass and obtains an event subspace in closed form by contrasting pool-level second-order statistics. A linear projection then yields event scores, with no pseudo-labels, tuning, or text generation. With a 2B backbone, NERVE matches or outperforms much larger MLLM-based methods on video anomaly detection, generalizes to four other event localization tasks and multiple MLLM families, and runs in real-time streaming mode. Scoring uses only the current clip, enabling causal inference without accessing future frames and keeping the per-clip readout cost independent of video length.
