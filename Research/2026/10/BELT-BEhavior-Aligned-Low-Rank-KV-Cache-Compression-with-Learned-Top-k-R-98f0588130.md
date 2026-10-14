---
title: "BELT : BEhavior-Aligned Low-Rank KV Cache Compression with Learned Top-k Rank Allocation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17966"
tags: ["BELT", "KV缓存压缩", "低秩压缩"]
---

# BELT : BEhavior-Aligned Low-Rank KV Cache Compression with Learned Top-k Rank Allocation

BELT以注意力分布为目标压缩KV缓存，LongBench最高超强基线23.3分，端到端提速3.3倍。

[阅读原文](https://arxiv.org/abs/2610.17966)

## 内容

arXiv:2610.17966v1 Announce Type: cross
Abstract: Long-context inference makes the key-value (KV) cache a major memory bottleneck for large language models. We propose BELT, a low-rank KV cache compression framework. Its key-side objective targets attention distributions rather than raw keys or pre-softmax logits, yielding a quadratic surrogate with a closed-form low-rank solution. A learned global rank allocator uses differentiable soft selection during training and hard selection at deployment to meet a user-specified component budget. Experiments demonstrate improved model quality under aggressive compression and increased decoding throughput at comparable accuracy. Evaluated across three LLMs and multiple benchmarks, BELT achieves up to 70% low-rank KV cache compression while outperforming the strongest baseline by up to 23.3 points on LongBench, and up to 17.8x overall KV cache reduction when combined with quantization. With Triton-based GPU kernels and a quantized cache, BELT delivers up to 2.7x speedup for the attention module and 3.3x end-to-end decoding throughput.
