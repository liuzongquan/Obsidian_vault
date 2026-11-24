---
title: "PackLoop: Row-Packed Self-Speculative Decoding for Looped Language Models under Concurrency"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30205"
tags: ["PackLoop", "自投机解码", "循环语言模型"]
---

# PackLoop: Row-Packed Self-Speculative Decoding for Looped Language Models under Concurrency

提出PackLoop仅在必读行内投机的行打包调度，在164个负载点上161点优于现有最优调度，中位加速1.25倍、最高1.76倍且输出精确一致。

[阅读原文](https://arxiv.org/abs/2611.30205)

## 内容

arXiv:2611.30205v1 Announce Type: cross
Abstract: Looped language models reuse one block of weights T times per token, trading parameters for test-time depth, but autoregressive decoding then pays T sequential passes per token. Self-speculative decoders recover 2-10x for a single request, yet their gains fade as requests share a GPU, and current practice is to speculate less as load grows. We show that what fails under load is the layout of speculative work, not speculation. In concurrent decoding the unit of cost is the row, one request advancing on one loop, which reads that loop's key-value (KV) cache once; additional positions inside a row are nearly free. Pipelined schedules such as the wavefront place every speculative position on a different loop, hence in a row of its own, so each token is still read T times. We present PackLoop, built on one principle: speculate only inside rows that are read anyway. Deep loops accumulate positions and advance them as a block in one row, context-copy proposals join the row that the first loop already reads, and a closed-form admission rule, the economic order quantity of inventory theory, sets how long to accumulate from a cost model calibrated once per engine. PackLoop is exact: in FP32 its output is token-for-token identical to autoregressive decoding, also under sampling and early exit. Across 164 load points spanning three GPUs, four Ouro models, six benchmarks, and contexts up to 32K tokens, one PackLoop configuration is faster than the best existing schedule, chosen per point, at 161 points (median 1.25x, up to 1.76x) and never significantly slower. Its lead grows with concurrency and context length, the regime in which existing self-speculation gains least.
