---
title: "Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04275"
tags: ["KV缓存量化", "多模态", "token重分组"]
---

# Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization

CATR按量化后注意力输出误差重分组token共享缩放因子，多模态基准等效位宽降14%至24.9%。

[阅读原文](https://arxiv.org/abs/2612.04275)

## 内容

arXiv:2612.04275v1 Announce Type: new
Abstract: Deploying vision-language models (VLMs) on memory-constrained GPUs motivates extremely low-bit KV cache quantization. In block-wise quantization of cached keys, the tokens in a block share a scale, so a single token can enlarge the quantization step size of the entire block, and the same key is reconstructed more or less accurately depending on which tokens share its block. This raises a central question: who should share a scale? Grouping by sequence position or key similarity does not account for the attention bias correction applied after quantization. Since regrouping changes the shared scales, it affects both key reconstruction and this correction, so lower key reconstruction error does not necessarily imply lower attention-output error after correction. We therefore propose Correction-Aware Token Regrouping (CATR), which optimizes scale sharing through token exchanges between blocks, guided by their estimated effect on the attention-layer output error after Jensen correction. CATR requires no training or calibration data and leaves the quantization bitwidth and KV cache storage unchanged. On five multimodal benchmarks with Qwen3-VL-2B, Qwen3-VL-4B, and InternVL3.5-4B, CATR attains the lowest effective KV bitwidth among the compared methods, using 14.0-24.9% fewer bits with comparable or higher average accuracy. Under a matched 2-bit configuration, it achieves the highest average accuracy on all three models.
