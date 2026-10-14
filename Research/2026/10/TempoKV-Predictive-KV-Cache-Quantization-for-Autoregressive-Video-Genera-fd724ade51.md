---
title: "TempoKV: Predictive KV Cache Quantization for Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15324"
tags: ["TempoKV", "KV缓存量化", "视频生成"]
---

# TempoKV: Predictive KV Cache Quantization for Autoregressive Video Generation

论文提出TempoKV预测式KV缓存量化，压缩最高6.71倍。

[阅读原文](https://arxiv.org/abs/2610.15324)

## 内容

arXiv:2610.15324v1 Announce Type: new
Abstract: Autoregressive (AR) video diffusion models enable streaming generation of long videos but suffer from significant memory overhead due to the rapidly growing KV cache. Existing KV cache quantization methods are primarily designed for LLMs and transfer poorly to video models, where activations exhibit different statistics and strong spatiotemporal redundancy. We observe that the video KV cache is largely predictable over time, with a clear asymmetry. Keys are highly predictable from their temporal history, while values depend primarily on the current key and need a short history of preceding values. Based on these observations, we propose \textbf{\method}, a training-free predictive KV cache quantization framework for AR video generation. \method predicts keys and values according to their distinct dependencies and stores only the residuals at low precision. Both predictors are lightweight, calibrated once offline by linear regression on a small set of BF16 samples, and remain fixed across prompts and generation runs. Experiments on Self-Forcing, Causal Forcing, and LongCat-Video-13B show that \method consistently achieves higher generation quality than existing KV cache quantization methods at comparable or higher compression ratios, reaching up to $6.71\times$ KV cache compression with the best overall quality--efficiency tradeoff. Our code will be released on GitHub.
