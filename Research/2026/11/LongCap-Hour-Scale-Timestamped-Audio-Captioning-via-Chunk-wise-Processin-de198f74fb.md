---
title: "LongCap: Hour-Scale Timestamped Audio Captioning via Chunk-wise Processing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11125"
tags: ["LongCap", "音频描述", "时间戳"]
---

# LongCap: Hour-Scale Timestamped Audio Captioning via Chunk-wise Processing

提出长时音频时间戳描述框架LongCap及LongCapBench，可外推到16小时音频并保持时间线准确。

[阅读原文](https://arxiv.org/abs/2611.11125)

## 内容

arXiv:2611.11125v1 Announce Type: new
Abstract: Describing hours of audio requires accurate event timing and sustained descriptive detail throughout the recording. We present LongCap, a framework for timestamped audio captioning (TAC), with the human-annotated LongCapBench and three diarization-inspired metrics: Timeline Error Rate (TER), Granularity Error Rate (GER), and Caption Similarity (tcpCapSim). LongCap interleaves audio chunks with structured event captions, using relative timestamps and retained context to support length extrapolation within a 1M-token inference context window. Event-level reannotation restores caption detail, while systematic studies examine model scaling, dependency supervision, and self-distillation. LongCap-Diar achieves strong benchmark results and extrapolates to 16 hours of concatenated audio despite training on recordings no longer than 40 minutes. Our TAC models are competitive with Qwen3.5-Omni-Plus on short clips, outperform evaluated baselines in caption similarity and timeline accuracy in segment-level comparisons on LongCapBench-TAC-Long, and caption full recordings approaching two hours. On LongCapBench-TAC, 9B and 35B-A3B offer favorable size-performance tradeoffs, while 122B-A10B substantially improves event-dependency recovery. These findings support long-horizon general audio understanding and provide a foundation for always-on voice agents.
