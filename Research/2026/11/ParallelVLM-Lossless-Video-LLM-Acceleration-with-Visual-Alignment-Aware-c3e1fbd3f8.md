---
title: "ParallelVLM: Lossless Video-LLM Acceleration with Visual Alignment Aware Parallel Speculative Decoding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.19610"
tags: ["ParallelVLM", "投机解码", "Video-LLM"]
---

# ParallelVLM: Lossless Video-LLM Acceleration with Visual Alignment Aware Parallel Speculative Decoding

论文提出ParallelVLM免训练投机解码框架，在LLaVA-OneVision-72B和Qwen2.5-VL-32B上分别加速3.36倍和2.42倍。

[阅读原文](https://arxiv.org/abs/2603.19610)

## 内容

arXiv:2603.19610v3 Announce Type: replace
Abstract: Although current Video-LLMs achieve impressive performance in video understanding tasks, their autoregressive decoding efficiency remains constrained by the massive number of video tokens. Visual token pruning can partially ease this bottleneck, yet existing approaches still suffer from information loss and yield only modest acceleration in decoding. In this paper, we propose ParallelVLM, a training-free draft-then-verify speculative decoding framework that overcomes both mutual waiting and limited speedup-ratio problems between draft and target models in long-video settings. ParallelVLM features two parallelized stages that maximize hardware utilization and incorporate an Unbiased Verifier-Guided Pruning strategy to better align the draft and target models by eliminating the positional bias in attention-guided pruning. Extensive experiments demonstrate that ParallelVLM effectively expands the draft window by $1.6\sim1.8\times$ with high accepted lengths, and accelerates various video understanding benchmarks by 3.36$\times$ on LLaVA-Onevision-72B and 2.42$\times$ on Qwen2.5-VL-32B compared with vanilla autoregressive decoding.
