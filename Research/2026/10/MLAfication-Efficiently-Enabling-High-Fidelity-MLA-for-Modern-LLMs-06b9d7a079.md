---
title: "MLAfication: Efficiently Enabling High-Fidelity MLA for Modern LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17202"
tags: ["MLAfiction", "MLA", "KV缓存压缩"]
---

# MLAfication: Efficiently Enabling High-Fidelity MLA for Modern LLMs

MLAfiction兼容QKNorm，Qwen3-30B-A3B吞吐提升5.35倍，KV缓存减少94.73%。

[阅读原文](https://arxiv.org/abs/2610.17202)

## 内容

arXiv:2610.17202v1 Announce Type: cross
Abstract: Multi-Head Latent Attention (MLA) compresses the KV cache into a latent representation, reducing inference memory and bandwidth. Existing MHA2MLA/TransMLA methods do not support QKNorm and require costly recovery on modern LLMs, especially MoE. We present MLAfication, a QKNorm-compatible, parameter-efficient extension of MHA2MLA. It combines calibrated KNorm, parameter-efficient distillation, contribution-aware Partial-RoPE, and activation-aware joint KV initialization. Across MHA and GQA models, including QKNorm- and MoE-equipped variants, MLAfication preserves performance under substantial KV-cache compression, surpasses the current SOTA on commonsense and long-context benchmarks, and extends MLA conversion to modern architectures. On Qwen3-30B-A3B, MLAfication delivers up to $5.35\times$ the serving throughput of BF16 GQA and, combined with 4-bit KV quantization, reduces the KV-cache footprint by $94.73\%$. Our code is available at https://github.com/JT-Ushio/MLAfication.
