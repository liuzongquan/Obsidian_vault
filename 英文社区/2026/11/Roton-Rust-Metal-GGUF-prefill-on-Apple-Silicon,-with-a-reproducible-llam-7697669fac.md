---
title: "Roton: Rust/Metal GGUF prefill on Apple Silicon, with a reproducible llama.cpp baseline"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-30T19:58:13+08:00"
link: "https://discuss.huggingface.co/t/roton-rust-metal-gguf-prefill-on-apple-silicon-with-a-reproducible-llama-cpp-baseline/192884"
tags: ["roton", "Metal GGUF", "chunked prefill"]
---

# Roton: Rust/Metal GGUF prefill on Apple Silicon, with a reproducible llama.cpp baseline

作者分享Rust/Metal实现的GGUF推理引擎roton，给出Qwen3-1.7B在M5 Pro上的分块prefill实测耗时。

[阅读原文](https://discuss.huggingface.co/t/roton-rust-metal-gguf-prefill-on-apple-silicon-with-a-reproducible-llama-cpp-baseline/192884)

## 内容

I maintain **roton**, an experimental MIT-licensed GGUF inference engine written in Rust and Metal. I’m sharing the implementation and measurements for people interested in Apple GPU inference kernels.

## How the prefill path works

Weights stay memory-mapped in their original GGUF representation. Decode uses packed quantized GEMV. For optional chunked prefill, the GPU expands one projection at a time into a reusable FP16 buffer, converts activations to FP16, and writes FP32 matrix-product output. Causal attention, absolute-position RoPE and the KV cache connect the chunks. Scratch allocation is capped at 512 MiB.

This trades extra staging and scratch memory for matrix-matrix work. Short prompts can still lose to the sequential path, and FP16 rounding can change generated tokens. Sequential prefill remains the default for the raw run command; the chunked paths can be selected explicitly.

The v0.4.0 source also adds dense Qwen2.5/Qwen3 handling, including Q/K/V biases, NeoX-style RoPE, explicit head dimensions and QK normalization, plus sampling and terminal chat. Validation is still narrow; adding architecture support is not a claim that every checkpoint works.

## Update: Qwen3-1.7B on the v0.5.0 release binary

I have now repeated the prefill experiment on Qwen3-1.7B Q4\_K\_M, using the public v0.5.0 binary on the same M5 Pro. These are raw prompts without a chat template, batch 64, a 1,024-token context and 16 generated tokens. Each value is the median of five fresh-process measurements after one discarded warmup per prompt/backend.

| Prompt tokens | Metal 3 prefill ms | MPP prefill ms | Metal 3 / MPP |
| --- | --- | --- | --- |
| 5 | 252.11 | 214.43 | 1.18x |
| 117 | 464.44 | 323.77 | 1.43x |
| 453 | 1575.33 | 1059.28 | 1.49x |

All 30 measured runs produced matching 16-token output within each prompt. This compares roton’s own paths and excludes startup/loading; it is not a Qwen3 comparison against llama.cpp. Runs were sequential, with Metal 3 measured before MPP; clocks and desktop activity were not isolated. The raw report records the exact prompts, binary/model hashes and every measured run. The earlier 22-token ChatML smoke figure is a different experiment and should not be mixed with these results.

v0.5.0 also adds a checksum-verifying installer and local JSON/SSE text endpoints. Both endpoint shapes passed basic text smoke checks, but tool calling and complete Claude Code/OpenCode workflows are not verified.

## The reference comparison changed the picture

These are **archived v0.3.0 measurements**, not a benchmark of the new Qwen support. Hardware: M5 Pro, 48 GiB, macOS 26.6.2. Model: SmolLM2-135M-Instruct Q5\_K\_S. This case uses 453 prompt tokens, 32 greedy output tokens and a 1,024-token context. Values are medians of five measured runs after a discarded warmup.

| Configuration | Native prefill ms | Decode steps/s | Whole command ms |
| --- | --- | --- | --- |
| roton sequential | 4395.50 | 54.9 | 5001.43 |
| roton Metal 3, batch 64 | 204.45 | 55.0 | 810.24 |
| roton MPP FP16, batch 64 | 131.85 | 55.0 | 738.99 |
| llama.cpp Metal, batch 64, FP32 KV, FA off | 52.87 | 460.1 | 263.07 |
| llama.cpp Metal, batch 512, FP16 KV, FA auto | 15.34 | 534.0 | 215.57 |

Batching substantially reduced roton’s own prefill cost, but the pinned llama.cpp reference remained faster on this workload. The long-context decode gap is the next profiling target: roton drops from roughly 368 steps/s on the five-token prompt to 55 here, while the reference stays above 460. These timings alone do not identify the bottleneck.

The full report includes 5-, 117- and 453-token cases, 75 measured runs, exact prompts, a model hash, build settings, raw JSON and a reproduction script. Output text matched across the five configurations for each of these three prompts; this is not general logit parity or a quality evaluation.

Important measurement limits: native timer boundaries differ; llama.cpp retains its internal warmup; desktop activity and clocks were not controlled. Whole-command time is not TTFT, and process RSS is not total GPU residency. The batch-512 reference also changes KV precision and attention selection, so it is not a batch-size-only comparison.

[Qwen3-1.7B raw data, reproduction commands and source repository](https://github.com/chainhelen/roton/blob/main/docs/QWEN3_BENCHMARKS.md) · [Pinned reference report, raw data and reproduction steps](https://github.com/chainhelen/roton/blob/main/docs/REFERENCE_BENCHMARKS.md)

Disclosure: maintainer post, drafted with AI assistance from the source and checked-in measurements.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/roton-rust-metal-gguf-prefill-on-apple-silicon-with-a-reproducible-llama-cpp-baseline/192884)
