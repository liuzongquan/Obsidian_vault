---
title: "Prospective Forcing: Learning to Look Ahead for Autoregressive Long Video Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14654"
tags: ["Prospective Forcing", "长视频扩散", "自回归生成"]
---

# Prospective Forcing: Learning to Look Ahead for Autoregressive Long Video Diffusion

提出Prospective Forcing多头部预测框架，为滚动窗口生成器附加偏移特定头预测不同未来时间步的块，并将自回归表示监督延伸至下一块之外，推理时用被接受的未来块预测跳过整窗计算。

[阅读原文](https://arxiv.org/abs/2610.14654)

## 内容

arXiv:2610.14654v1 Announce Type: cross
Abstract: Autoregressive video generators synthesize long videos through chunk-wise rollouts, yet they are typically trained to predict only the immediate future. This limited prediction horizon makes it challenging to maintain video quality over extended rollouts. To address this problem, we introduce Prospective Forcing, a multi-head prediction framework that injects long-range predictive signals into autoregressive video representations. Built on a rolling-window generator, Prospective Forcing attaches lightweight, offset-specific heads that share the same conditioning information and independently predict chunks at different future temporal offsets. By extending supervision beyond the next chunk, these heads encourage the shared history representation to retain information useful for longer-horizon prediction, supporting temporally consistent generation. At inference time, we accelerate sampling by using accepted future-chunk predictions to skip full-window backbone executions. We equip the head with learnable embeddings to generate multiple candidates for the next chunk, and a learned verifier either selects a candidate or rejects all and falls back to standard autoregressive generation.
