---
title: "DRetHTR: Linear-Time Decoder-Only Retentive Network for Handwritten Text Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.17387"
tags: ["DRetHTR", "RetNet", "手写识别"]
---

# DRetHTR: Linear-Time Decoder-Only Retentive Network for Handwritten Text Recognition

提出DRetHTR仅解码器RetNet手写文本识别模型，避免KV缓存增长，推理快1.6-1.9倍、内存少38-42%，IAM-A字符错误率2.26%。

[阅读原文](https://arxiv.org/abs/2602.17387)

## 内容

arXiv:2602.17387v2 Announce Type: replace
Abstract: State-of-the-art handwritten text recognition (HTR) systems commonly use Transformers, whose growing key-value (KV) cache makes decoding slow and memory-intensive. We introduce DRetHTR, a decoder-only model built on Retentive Networks (RetNet). Compared to an equally sized decoder-only Transformer baseline, DRetHTR delivers 1.6-1.9x faster inference with 38-42% less memory usage, without loss of accuracy. By replacing softmax attention with softmax-free retention and injecting multi-scale sequential priors, DRetHTR avoids a growing KV cache: decoding is linear in output length in both time and memory. To recover the local-to-global inductive bias of attention, we propose layer-wise gamma scaling, which progressively enlarges the effective retention horizon in deeper layers. This encourages early layers to model short-range dependencies and later layers to capture broader context, mitigating the flexibility gap introduced by removing softmax. Consequently, DRetHTR achieves best reported test character error rates of 2.26% on IAM-A and 1.81% on RIMES, while remaining competitive on READ-2016 with 4.21%. Evaluation across ten handwriting datasets and nine scene-text benchmarks further confirms the robustness of the model across diverse languages, scripts, writing styles, and imaging conditions. This demonstrates that decoder-only RetNet enables Transformer-level HTR accuracy with substantially improved decoding speed and memory efficiency.
