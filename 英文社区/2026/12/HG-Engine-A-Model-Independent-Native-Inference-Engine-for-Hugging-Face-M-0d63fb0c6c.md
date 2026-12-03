---
title: "HG Engine: A Model-Independent Native Inference Engine for Hugging Face Models"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-12-03T12:24:28+08:00"
link: "https://discuss.huggingface.co/t/hg-engine-a-model-independent-native-inference-engine-for-hugging-face-models/193037"
tags: ["HG Engine", "4bit量化", "推理引擎"]
---

# HG Engine: A Model-Independent Native Inference Engine for Hugging Face Models

作者发布 C11 编写的模型无关推理引擎 HG，支持 CUDA/ROCm 与 4bit 权重，并公开多卡基准账本。

[阅读原文](https://discuss.huggingface.co/t/hg-engine-a-model-independent-native-inference-engine-for-hugging-face-models/193037)

## 内容

We’ve been working on a different approach to open-model inference.

**HG (Hadamard-Grouped)** is a model-independent inference format and native execution engine built in C11, with CUDA/ROCm acceleration.

The idea is simple: reduce weight movement, improve memory bandwidth utilization, and make better use of available compute instead of relying entirely on conventional inference stacks.

What we’ve built so far:

- Native CPU SIMD and NVIDIA CUDA / AMD ROCm execution.

- HG4-16R 4-bit weight representation with Hadamard-based grouping.

- Hugging Face model porting into HG format.

- GPU-resident inference and multi-request weight-sharing.

- OpenAI-compatible serving and binary token transport.

We’ve published benchmark ledgers across RTX 3090, RTX 4090, L40S and H100 hardware, covering multiple model architectures.

We also provide a small, reproducible verification suite that can run without a GPU or API key.

We’d like the Hugging Face community to challenge this approach.

We’re particularly interested in testing more architectures, independent reproductions, identifying limitations, and contributions from inference engineers.

Links

- HG Engine & technical explanation: [HG Engine — Clover](https://cloverframework.com/hg-format/)

- Published benchmark ledgers: [clover-framework/benchmarks/public-runs-20261126 at main · santhoshsathish94/clover-framework · GitHub](https://github.com/santhoshsathish94/clover-framework/tree/main/benchmarks/public-runs-20261126)

[![1000153736](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/5/4/5433fcdc29cb5472d3b37b7bf35d572b5dbb697e_2_690x388.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/5/4/5433fcdc29cb5472d3b37b7bf35d572b5dbb697e.jpeg "1000153736")

This is an ongoing engineering effort. Independent verification and criticism are welcome.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/hg-engine-a-model-independent-native-inference-engine-for-hugging-face-models/193037)
