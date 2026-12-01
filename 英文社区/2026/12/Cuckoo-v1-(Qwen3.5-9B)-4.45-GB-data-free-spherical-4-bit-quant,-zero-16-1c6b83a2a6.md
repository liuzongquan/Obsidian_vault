---
title: "Cuckoo v1 (Qwen3.5-9B): 4.45 GB data-free spherical 4-bit quant, zero 16-bit loss, 20-55% shorter"
source: "Hugging Face Forums"
category: "英文社区"
score: 78
published: "2026-12-01T16:19:13+08:00"
link: "https://discuss.huggingface.co/t/cuckoo-v1-qwen3-5-9b-4-45-gb-data-free-spherical-4-bit-quant-zero-16-bit-loss-20-55-shorter/192917"
tags: ["Qwen3.5-9B", "球形4-bit量化", "4.45GB"]
---

# Cuckoo v1 (Qwen3.5-9B): 4.45 GB data-free spherical 4-bit quant, zero 16-bit loss, 20-55% shorter

作者将 Qwen3.5-9B 无校准数据量化到 4.45GB，称多项基准持平 16-bit 且更快更短。

[阅读原文](https://discuss.huggingface.co/t/cuckoo-v1-qwen3-5-9b-4-45-gb-data-free-spherical-4-bit-quant-zero-16-bit-loss-20-55-shorter/192917)

## 内容

I converted Qwen/Qwen3.5-9B (17 GB in 16-bit) into a 4.45 GB model using data-free spherical 4-bit quantization (zero calibration texts) with a baked-in norm-preserving anti-loop weight edit (114 rotations in layers 28 to 31, leaving layers 0 to 27 untouched).

It matches or beats 16-bit accuracy at 27% of the size, runs 3.6x faster (59 tok/s on Apple M1 Max with the optional 123 MB native MTP module), and uses one fixed profile (temperature 0.6, presence penalty 0.75) for code, math, science, and instructions instead of switching between two incompatible profiles.

Here are the results against the official Qwen3.5-9B 16-bit and standard 4-bit profiles (tools disabled; all raw traces and SHA-256 checksums are in the repo):

* All 8K benchmarks combined (448 tasks): 93% with 2.5% cutoffs and 0% loops, vs. 92% in 16-bit (4.2% cutoffs) and 88% in standard 4-bit (9.4% cutoffs)
* MultiPL-E Code (48 tasks, 8K): 79% with 0% cutoffs and 0.7k avg tokens, vs. 77% in 16-bit (6.3%, 1.6k) and 60% in 4-bit (29%, 4.2k)
* GSM8K-200 (8K): 94% (2.2k tokens) vs. 89% in 16-bit (2.8k) and 89% in 4-bit (3.4k)
* ARC-Challenge-200 (8K): 97% (0.9k tokens) vs. 98% in 16-bit (1.3k) and 94% in 4-bit (2.1k)
* AIME 2026 (30 tasks, 32K): 67% (25k tokens) vs. 66% in 16-bit (25k)
* AllenAI IFBench (100 paired, 32K): 67% strict (8.6k tokens) vs. 64% in 16-bit (11k); full 300-prompt set is 63% strict / 65% loose
* 260K context on a single 16 GB T4: 6/6 retrieval and arithmetic checks pass at 13 GB peak VRAM (4.45 GB weights + uncompressed FP16 KV-cache of 1 GB at 32K, 4 GB at 131K, 8 GB at 260K, vs. ~25 GB RAM in 16-bit)

[![Cuckoo v1 MultiPL-E Code 8K](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/2/e/2ecb4618d06c61e21ee9d99047867524d644e7b3_2_500x500.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/2/e/2ecb4618d06c61e21ee9d99047867524d644e7b3.png "Cuckoo v1 MultiPL-E Code 8K")

Runs standalone on Apple Metal and NVIDIA CUDA, with a local OpenAI/Ollama API server (Open WebUI, Cursor, Continue) and a 1-click free Google Colab T4 notebook:

Weights (4.45 GB + 123 MB MTP, plus linked Space and Colab T4 demo):

[huggingface.co](https://huggingface.co/Nondual-Observer/Qwen3.5-9B-DOT-Cuckoo)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/a/6/a6a354186a2b39dd53debeb362fa4c46a781ebfa_2_690x372.png)

### [Nondual-Observer/Qwen3.5-9B-DOT-Cuckoo · Hugging Face](https://huggingface.co/Nondual-Observer/Qwen3.5-9B-DOT-Cuckoo)

Text Generation model. Download, explore files and run it on Hugging Face.

GitHub (Metal/CUDA engine, OpenAI/Ollama server, traces, Paper 1):

Repository
[Nondual-Observer/cuckoo-v1](https://github.com/Nondual-Observer/cuckoo-v1)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/8/e/8ef1fc446241f12c40d592ea93ce0575cb150762_2_690x344.png)

### [GitHub - Nondual-Observer/cuckoo-v1: Cuckoo v1: 4.45 GB data-free 4-bit build of...](https://github.com/Nondual-Observer/cuckoo-v1)

Cuckoo v1: 4.45 GB data-free 4-bit build of Qwen3.5-9B with localized norm-preserving reasoning control (Apple Metal + NVIDIA CUDA)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/cuckoo-v1-qwen3-5-9b-4-45-gb-data-free-spherical-4-bit-quant-zero-16-bit-loss-20-55-shorter/192917)
