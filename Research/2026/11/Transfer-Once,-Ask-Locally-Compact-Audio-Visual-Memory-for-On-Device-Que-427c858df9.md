---
title: "Transfer Once, Ask Locally: Compact Audio-Visual Memory for On-Device Question Answering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23085"
tags: ["音视频问答", "Token剪枝", "端侧"]
---

# Transfer Once, Ask Locally: Compact Audio-Visual Memory for On-Device Question Answering

论文提出免训练音视频Token剪枝框架，在传输前构建紧凑记忆，在多个视频问答基准上保持或提升准确率并降低端侧延迟。

[阅读原文](https://arxiv.org/abs/2611.23085)

## 内容

arXiv:2611.23085v1 Announce Type: new
Abstract: Audio-visual question answering on lightweight user devices requires balancing speed, memory usage, privacy, and communication. One approach is to run audio-visual encoders on a server and a lightweight language decoder on the user device, keeping questions local while offloading media encoding. However, transferring and processing the full multimodal representation remains costly. We propose a training-free, query-agnostic token pruning framework that constructs a compact, reusable memory before transmission. We define video spatio-temporal blocks and aligned audio windows as players and estimate their importance through Monte Carlo Shapley valuation. We use an embedding coverage objective that combines query-independent utility with cross-modal redundancy calibration and rewards unimodal diversity through marginal coverage gains. We retain the original token embeddings of high-scoring players under a limited token budget and transfer the resulting memory once for reuse across subsequent local questions. Experiments on Video-MME, Daily-Omni, and Video-Holmes using video-SALMONN 2+ (3B) and video-SALMONN 2 Pro (4B) show that our method achieves the best or tied-best QA accuracy among the compared compression methods across all evaluated settings. On Daily-Omni with video-SALMONN 2+ (3B) at 80\% pruning, our method improves accuracy by 12.86--14.62 percentage points over these methods while achieving the lowest device-side LLM prefill and decoding latency, with up to $1.92\times$ decoding speedup at comparable embedding memory usage.
