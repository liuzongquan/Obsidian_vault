---
title: "DriveSink: Visual Token Compression with Attention-Sink Compensation for Driving MLLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05634"
tags: ["DriveSink", "视觉Token压缩", "注意力汇聚"]
---

# DriveSink: Visual Token Compression with Attention-Sink Compensation for Driving MLLMs

提出DriveSink把Token选择与信息补偿分离，仅保留10%-25%视觉Token仍性能稳健，预填充加速最高3.19倍。

[阅读原文](https://arxiv.org/abs/2612.05634)

## 内容

arXiv:2612.05634v1 Announce Type: cross
Abstract: Autonomous-driving MLLMs take long videos from multiple high-resolution cameras as visual input. These inputs are encoded into extensive visual-token sequences that substantially increase computational cost and inference latency. Existing methods reduce this overhead by retaining only highly ranked tokens and discarding the remainder. Yet the discarded tokens may collectively encode complementary scene context that remains valuable for driving-related reasoning. Motivated by this observation, we propose DriveSink, a visual token compression framework that separates token selection from information compensation. DriveSink first derives a unified relevance score from token utility and view-wise scene importance. Guided by this score, the compression branch retains diverse and task-relevant visual evidence, while the attention-sink branch summarizes the remaining information into the BOS attention sink. This independent design preserves broader scene information under aggressive token reduction. Experiments on four driving benchmarks show that DriveSink maintains robust performance with only 10\%--25\% of visual tokens and achieves up to a $3.19\times$ prefill speedup with negligible additional overhead. The code is available at https://github.com/msls38/DriveSink
