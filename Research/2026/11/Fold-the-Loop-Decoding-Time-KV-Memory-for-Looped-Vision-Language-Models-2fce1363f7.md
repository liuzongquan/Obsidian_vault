---
title: "Fold the Loop: Decoding-Time KV Memory for Looped Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25369"
tags: ["FoldCache", "循环VLM", "KV缓存压缩"]
---

# Fold the Loop: Decoding-Time KV Memory for Looped Vision-Language Models

提出FoldCache，沿循环轴分组复用模块内最终视觉KV；LoopVL上前缀KV内存减半且保持五个基准准确率，批大小最高1.7倍。

[阅读原文](https://arxiv.org/abs/2611.25369)

## 内容

arXiv:2611.25369v2 Announce Type: replace
Abstract: Looped vision-language models (VLMs) deepen visual reasoning by repeatedly applying weight-tied modules. However, their decoding memory grows with recurrent depth and limits the image size and batch size that fit in a fixed memory budget. Each recurrent step produces its own key-value (KV) states, so the cache holds several copies of the same image. We find that, after an exact prefill, earlier steps still need access to visual information but can reuse the final visual KV within the same module. We propose FoldCache, which compresses visual KV along the recurrent axis while preserving the full prefill computation. FoldCache partitions recurrent steps within each module into groups and retains the final visual KV of each group for its members to share during decoding. Sharing stays within module boundaries, while question and answer KV remain separate for each step. The grouping granularity controls the degree of compression, and folding can be combined with token eviction and quantization to further reduce memory use. On LoopVL, FoldCache approximately halves prefix KV memory while matching full-cache accuracy on five open-ended benchmarks. These memory savings support batch sizes up to 1.7 times those of a full cache under the same GPU memory budget, and up to 2.6 times with the more aggressive FoldCache-Lite.
