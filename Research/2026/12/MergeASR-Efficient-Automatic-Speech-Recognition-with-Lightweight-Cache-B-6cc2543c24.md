---
title: "MergeASR: Efficient Automatic Speech Recognition with Lightweight Cache-Based Token Merging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39333"
tags: ["MergeASR", "语音识别", "Token合并"]
---

# MergeASR: Efficient Automatic Speech Recognition with Lightweight Cache-Based Token Merging

提出MergeASR软硬件协同Token合并框架，用缓存匹配与轻量引擎加速语音识别，实时转录提速1.49倍且WER仅升0.38个百分点。

[阅读原文](https://arxiv.org/abs/2611.39333)

## 内容

arXiv:2611.39333v1 Announce Type: cross
Abstract: Dense acoustic tokens in automatic speech recognition (ASR) models lead to substantial computational demand. Token merging, widely applied in vision Transformers, is a promising solution that can reduce the number of tokens by merging similar ones while preserving output accuracy. However, applying token merging directly to ASR makes it hard to achieve a good tradeoff between inference efficiency and transcription quality due to ASR's heterogeneous encoder-decoder architecture and distinct acoustic-token similarity patterns. In this paper, we propose MergeASR, a hardware-software co-designed token-merging framework for efficient ASR inference. MergeASR adopts a component-aware merging policy to avoid redundant matching in different ASR components. Then, a cache-based token matching method is applied to efficiently identify similar tokens by exploiting temporally local similarity patterns among acoustic tokens. Finally, we design a lightweight, plug-and-play token-merging engine that hides matching and merging latency during ASR execution with minimal hardware overhead. Experiments demonstrate that, for real-time transcription, MergeASR provides $1.49\times$ inference speedup, with a slight increase of only 0.38 percentage points in word error rate on challenging speech recordings.
