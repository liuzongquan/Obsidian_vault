---
title: "Weak Labels Suffice to Read Out Event Response Patterns from Frozen MLLM Neurons"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39456"
tags: ["NERVE", "视频事件定位", "神经元读出"]
---

# Weak Labels Suffice to Read Out Event Response Patterns from Frozen MLLM Neurons

提出NERVE读取冻结MLLM神经元激活，通过闭式事件子空间和线性投影定位视频事件，无需伪标签或微调。

[阅读原文](https://arxiv.org/abs/2611.39456)

## 内容

arXiv:2611.39456v1 Announce Type: new
Abstract: Video event localization usually has only video-level labels, while events occupy a small fraction of each positive video. Existing methods either iterate on clip pseudo-labels, which accumulates errors, or rely on autoregressive MLLM generation, which is slow and often requires fine-tuning. We find that when events occur, the joint activations of frozen MLLM neurons exhibit low-dimensional event response patterns. After whitening with reference statistics, background dilution rescales but does not rotate the event directions, so video-level labels suffice to recover them. We propose NERVE (NEuron Readout of Video Events), which reads neuron activations in a single forward pass and obtains an event subspace in closed form by contrasting pool-level second-order statistics. A linear projection then yields event scores, with no pseudo-labels, tuning, or text generation. With a 2B backbone, NERVE matches or outperforms much larger MLLM-based methods on video anomaly detection, generalizes to four other event localization tasks and multiple MLLM families, and runs in real-time streaming mode. Scoring uses only the current clip, enabling causal inference without accessing future frames and keeping the per-clip readout cost independent of video length.
