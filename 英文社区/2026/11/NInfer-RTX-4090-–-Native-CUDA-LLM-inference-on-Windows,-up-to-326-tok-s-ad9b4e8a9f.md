---
title: "NInfer RTX 4090 – Native CUDA LLM inference on Windows, up to 326 tok/s with Qwen 27B and DFlash2 in short benchmarks"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-11-26T22:55:29+08:00"
link: "https://discuss.huggingface.co/t/ninfer-rtx-4090-native-cuda-llm-inference-on-windows-up-to-326-tok-s-with-qwen-27b-and-dflash2-in-short-benchmarks/192681"
tags: ["NInfer", "RTX 4090", "326 tok/s"]
---

# NInfer RTX 4090 – Native CUDA LLM inference on Windows, up to 326 tok/s with Qwen 27B and DFlash2 in short benchmarks

开发者发布NInfer RTX 4090 v0.1.4，原生CUDA推理Qwen 27B在短基准达326 tok/s。

[阅读原文](https://discuss.huggingface.co/t/ninfer-rtx-4090-native-cuda-llm-inference-on-windows-up-to-326-tok-s-with-qwen-27b-and-dflash2-in-short-benchmarks/192681)

## 内容

Hey everyone,

I’ve been working on an independently maintained version of NInfer-all, specifically optimized for the RTX 4090 and its SM89 architecture.

The goal is to get as much performance as possible out of a single 24GB GPU while running larger local models, especially for coding and long-context workloads.

I’ve just released v0.1.4 as a stable, GPU-tested Windows build.

**Features:**

* Native C++/CUDA 13.4 inference
* RTX 4090 / SM89 optimizations
* DFlash2 and MTP speculative decoding
* Qwen3.8 27B and Ternary Bonsai 2.5 support
* Quantized KV cache (rk4v4, rk8v4, etc.)
* Hybrid prefix caching
* OpenAI- and Anthropic-compatible APIs
* Portable Windows binaries
* Apache 2.0 license

**Recent RTX 4090 benchmarks:**

| Model / Backend | Decode |
| --- | --- |
| Qwen 27B IQ3\_S – No speculation | 70.38 tok/s |
| Qwen 27B – MTP K5 | 242.59 tok/s |
| Qwen 27B – DFlash2 K5 | 257.13 tok/s |
| Qwen 27B – DFlash2 K7 | 326.41 tok/s |
| Qwen 27B – DFlash2 K9 | 269.33 tok/s |
| Bonsai 2.5 PTQ1\_0 – MTP K3 | 291.69 tok/s |
| Bonsai 2.5 PQ2\_0 – MTP K3 | 323.88 tok/s |

These are short synthetic engine benchmarks with 2048 prompt tokens and 128 timed decode tokens, not guaranteed real-world serving speeds. The methodology and measurement data are publicly available.

I’ve also built a project website with an interactive VRAM calculator, launch command generator, model downloads, installation guides and benchmark results.

**GitHub:** [GitHub - spk-c/ninfer-all-rtx4090: Native RTX 4090 (SM89) CUDA 13.4 local LLM inference engine. Qwen, Bonsai, GGUF-derived artifacts, DFlash2, MTP, OpenAI-compatible API and portable Windows binaries. · GitHub](https://github.com/spk-c/ninfer-all-rtx4090)

**Project website:** [NInfer-all RTX 4090 | Local LLM inference on Windows & CUDA](https://spk-c.github.io/ninfer-all-rtx4090/)

Credit to the original NInfer and NInfer-all developers. This project builds on their work.

I’d love to hear feedback from other RTX 4090 owners, especially people running local coding agents with 64K–192K contexts.

If you try it, please share your results, even if they’re worse than expected. I’m interested in finding bottlenecks and improving the engine further.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/ninfer-rtx-4090-native-cuda-llm-inference-on-windows-up-to-326-tok-s-with-qwen-27b-and-dflash2-in-short-benchmarks/192681)
