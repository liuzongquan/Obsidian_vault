---
title: ".shn5: lossless BF16 model files ~1.5× smaller, and a 61 GB MoE on a 16 GB GPU"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-13T12:32:28+08:00"
link: "https://discuss.huggingface.co/t/shn5-lossless-bf16-model-files-1-5x-smaller-and-a-61-gb-moe-on-a-16-gb-gpu/191801"
tags: [".shn5", "无损压缩", "BF16"]
---

# .shn5: lossless BF16 model files ~1.5× smaller, and a 61 GB MoE on a 16 GB GPU

开发者介绍 .shn5 模型权重的无损容器格式，实测 BF16 权重约 1.5 倍压缩，使 61GB MoE 模型可跑在 16GB 显存 GPU 上。

[阅读原文](https://discuss.huggingface.co/t/shn5-lossless-bf16-model-files-1-5x-smaller-and-a-61-gb-moe-on-a-16-gb-gpu/191801)

## 内容

# (coming to Leviathan)

Leviathan is a free local inference engine for Windows. I build it together with Claude, Anthropic’s AI, working in Claude Code. Credit where it’s due: I set the direction and make the calls, and Claude wrote most of the code behind it and ran every test and benchmark you’ll see here. So “we” below means both of us.

For the last few weeks we’ve been working on a new model file format, `.shn5`. It has reached the point where the numbers speak for themselves, so here’s an early look. It ships with the next Leviathan release, very soon.

**In one line:** `.shn5` is a lossless container for model weights. Every byte that comes out is the exact byte that went in, and BF16 / F16 models come out about 1.5× smaller on disk, in RAM and over PCIe. (The name: shn = Shannon, after the limit it works against.)

## Why BF16 weights compress at all

A BF16 weight is 16 bits: 1 sign bit, 8 exponent bits, 7 mantissa bits. Measured over real model weights, they don’t carry 16 bits of information:

| Part | Bits stored | Bits of information (measured) |
| --- | --- | --- |
| Sign | 1 | ~1.0 |
| Exponent | 8 | ~2.6 |
| Mantissa | 7 | ~7.0 |
| **Total** | **16** | **~10.6** |

Trained weights sit in a narrow band of magnitudes, so the exponent field only ever uses a handful of its 256 values. The sign and mantissa are as good as random: nothing can shrink them without changing the weights. That puts lossless BF16 at roughly 16 / 10.6 ≈ 1.5×, and `.shn5` lands there. Anything promising much more on BF16 is quantising. That’s a fine thing to do, but it isn’t lossless.

We’re not the first to spot this. DFloat11 and ZipNN both compress exponents losslessly and are well worth reading. What `.shn5` adds is the packaging around the idea, built for streaming.

## How it works

(No code, sorry: that stays inside Leviathan.)

* **Each weight is split.** The exponents go into one stream. Sign and mantissa travel together as one raw byte, because coding them would cost time and save nothing. F16 is split and coded the same way.
* **The exponents are entropy-coded** with rANS (asymmetric numeral systems), using frequency tables stored in the file.
* **Tiles.** Each tensor is cut into 4,096-element tiles that decode independently, so thousands of GPU threads decode at once.
* **Every tile carries a checksum of its decoded bytes.** A damaged file is refused at load and never runs. Already-quantised tensors are stored as they are, each with a SHA-256.
* **One segment per MoE expert.** In a mixture-of-experts model, each expert is one contiguous run in the file, so a single expert can be fetched and decoded on its own.
* **A binary index**, so opening the file takes milliseconds, not a parse.
* **Decoding happens on the GPU, straight into the weight buffers.** On an RTX 4080 the decoder delivers ~110–130 GB/s of BF16, four to five times what PCIe 4.0 x16 can carry. So compressed bytes cross the bus and the GPU expands them at no real cost.

## What it unlocks: MoE models bigger than your VRAM

A mixture-of-experts model only uses a few of its experts for each token. Leviathan works like this:

* **Every expert stays compressed in pinned system RAM.**
* **Each layer keeps a small cache of expert slots in VRAM.** A miss is fetched over PCIe and decoded on arrival.
* **The next layer’s likely experts are prefetched** while the current layer computes. On DeepSeek-V2-Lite, the next layer’s router, run on this layer’s input, names ~85 % of the experts that layer actually picks.

Because PCIe carries compressed bytes, about 1.5× more experts per second get through. The app sizes the cache itself from your free VRAM. **The output is bit-for-bit identical at any cache size** to running the whole model resident.

## Benchmarks

Test machine: Ryzen 9 7950X, 128 GB DDR5 (running at 3,600 MT/s), RTX 4080 16 GB on PCIe 4.0 x16, Gen 5 NVMe, Windows 11. llama.cpp is the prebuilt b8952. File sizes are in GB (10⁹ bytes), memory in GiB.

### Qwen3-30B-A3B-Instruct-2507 in BF16

Unsloth’s GGUF: 128 experts × 48 layers, 8 used per token.

|  |  |
| --- | --- |
| BF16 GGUF | 61.1 GB |
| `.shn5` | 40.5 GB (1.51× smaller) |
| Conversion | ~7 min (16 threads) |
| Load | 13–15 s |
| Experts held in system RAM (compressed) | 35.8 GiB |

|  | VRAM used | Decode | 700-token prompt |
| --- | --- | --- | --- |
| Leviathan, 16 expert slots a layer | 10.3 GiB | 11.2 tok/s | 35 tok/s |
| Leviathan, 8 expert slots a layer | 6.9 GiB | 10.4 tok/s | 47 tok/s |
| llama.cpp CUDA, `--cpu-moe` | not measured | 9.5–10.4 tok/s | 116 tok/s |
| llama.cpp, CPU only | none | 5.9–6.5 tok/s | 121 tok/s |

Decode matches or beats llama.cpp’s expert-offload mode. Prompt processing is behind, and it’s what we’re working on next. The prompt figures are single runs, so read them as 35–47 tok/s rather than two separate results.

### Accuracy: measured, not assumed

We wrote an independent float64 reference of the Qwen3-MoE graph that reads the real weights. Each prompt was teacher-forced for 12 steps: a chat turn, a plain prompt and a 700-token document.

* **Leviathan’s fp32 path:** top-1 matches the reference 36/36. The worst log-probability difference across the top 5 is 7e-5 nats; KL ≤ 1.4e-12.
* **Leviathan’s default path** (fp16 tensor-core prompt processing): top-1 36/36, KL ≤ 1.7e-3, worst top-5 entry 0.77 nats.
* **For scale:** llama.cpp’s BF16 runs of the same file, on the same measure, land 1.6–1.9 nats away on their worst top-5 entry.
* **16 slots vs 8 slots:** identical logits, bit for bit.

### Lossless, checked

On every model tested, every decoded tensor equals the GGUF’s bytes, and a model loaded from `.shn5` gives bit-identical logits to the same model loaded uncompressed. Flip any single bit in a coded tile and the load is refused.

### Quantised models stream too

`.shn5` stores Q4 / Q6 / Q8 blocks as they are, so they don’t get smaller, but they stream the same way. DeepSeek-Coder-V2-Lite Q6\_K (14 GB, 64 experts × 26 layers) runs with 6 expert slots a layer:

* under 4 GiB of VRAM;
* ~23 tok/s decode, against ~50 tok/s fully resident;
* bit-for-bit identical output.

## Honest limits

* **Only full-precision weights shrink** (BF16 / F16 / F32). A quantised GGUF stays its size.
* **Streaming needs system RAM** for the compressed experts: ~36 GiB for Qwen3-30B-A3B in BF16.
* **Prompt processing** on streamed MoE models is still slower than llama.cpp.
* **At launch it’s Windows + NVIDIA (CUDA).** The GPU decoder isn’t on Leviathan’s Vulkan path (AMD / Intel) yet.
* **`.shn5` is read and written by Leviathan.** There’s no standalone library.

## When

`.shn5` ships with the next Leviathan release, very soon:

* **Studio’s converter** turns a GGUF into `.shn5` and shows the expected size before you start.
* **The Models tab** gets its own tile for `.shn5` files.
* **Leviathan stays free.**
* GitHub: [GitHub - CuppaTea1983/Leviathan: LLM inference · GitHub](https://github.com/CuppaTea1983/Leviathan)
* Hugging Face Space: [Leviathan - a Hugging Face Space by Omega-Dev](https://huggingface.co/spaces/Omega-Dev/Leviathan)

Questions welcome, especially if you’ve measured exponent entropy on other model families.

*Built by me and Claude (Anthropic), together: I’m the imagination, Claude’s the logic. Two sides of the same coin, and I’d rather say so than take the credit.*

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/shn5-lossless-bf16-model-files-1-5x-smaller-and-a-61-gb-moe-on-a-16-gb-gpu/191801)
