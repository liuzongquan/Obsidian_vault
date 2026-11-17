---
title: "Local LLM generation on a consumer GPU: layer-streamed Qwen3.5 inference"
source: "Hugging Face Forums"
category: "英文社区"
score: 78
published: "2026-11-18T07:14:44+08:00"
link: "https://discuss.huggingface.co/t/local-llm-generation-on-a-consumer-gpu-layer-streamed-qwen3-5-inference/192001"
tags: ["AirColibri", "Qwen3.5", "分层推理"]
---

# Local LLM generation on a consumer GPU: layer-streamed Qwen3.5 inference

开发者发布AirColibri 1.0.0，可在显存不足时分层流式运行Qwen3.5-9B。

[阅读原文](https://discuss.huggingface.co/t/local-llm-generation-on-a-consumer-gpu-layer-streamed-qwen3-5-inference/192001)

## 内容

I have been working on a small Python stack for local LLM generation on a consumer NVIDIA GPU — specifically the Qwen3.5 hybrid architecture (Gated DeltaNet + attention), when the card does not have enough VRAM to keep every layer resident. The first public release is AirColibri 1.0.0, licensed Apache-2.0:

<https://github.com/DIIIUA/air-colibri>

The recommended checkpoint is the official Hub repo:

[huggingface.co](https://huggingface.co/Qwen/Qwen3.5-9B)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/1/5/1569e0dda2e85622abc7fbde161d45d3edd919b4_2_690x372.png)

### [Qwen/Qwen3.5-9B · Hugging Face](https://huggingface.co/Qwen/Qwen3.5-9B)

Image-Text-to-Text model with 10B parameters. Download, explore files and run it on Hugging Face.

What I wanted to avoid was a converter step and a second full copy of the weights. AirColibri reads the standard Hugging Face shards (`model-0000X-of-0000N.safetensors` plus `model.safetensors.index.json`) directly. On first start it builds a Q4 cache once (W4A16, group size 64) under `data/q4-g64-cache/`. There is no PyPI package: on Windows use `aircolibri.cmd`, on any OS use `python aircolibri.py`. `aircolibri doctor --model Qwen/Qwen3.5-9B` downloads the shards (~19 GB) and checks the setup.

VRAM is planned from the free memory at start, not from a fixed card profile:

* `--vram-mode normal` (default) takes almost all free VRAM, but keeps a reserve for the OS, the KV/DeltaNet state of `--max-context` tokens, and the prefill workspace, so long prompts are less likely to run out of memory.
* `--vram-mode turbo` uses all free VRAM with a minimal reserve.

If the quantized model fits, every layer stays resident. If it does not, the remaining budget is split into equal slots that rotate roles — computing, cleaning, and receiving the next layer — so the next layer is already on the GPU when the current one finishes. Prefill is chunked (`--prefill-chunk`, default 512 tokens), and only the last position is projected onto the 248k-token vocabulary.

Documented hardware: an NVIDIA GPU with CUDA. I tested on an RTX 3060 Ti 8 GB. The README says cards with about 4 GB stream part of the layers. Windows x64 or Linux, Python 3.12, PyTorch 2.6 with CUDA 12.4.

`aircolibri serve` starts a LAN server with a built-in web chat at `/` and an OpenAI-compatible `POST /v1/chat/completions` (JSON or SSE) on port 8787. Generation can be stopped immediately with `POST /v1/chat/stop`, or by closing the client connection, including during prefill. Only one generation runs at a time. The server is open on the LAN by default; `--require-auth` enables a Bearer key.

A few caveats worth stating up front:

* Q4 is lossy. Against the original weights, the README reports a logit cosine similarity of about 0.987–0.993. “Bit-exact” only compares the fused kernels to a reference Q4 path, not to BF16.
* The only speed numbers I have published are for the 3060 Ti, Qwen3.5-9B, all layers resident, 400-token answers, one at a time: about 31 tok/s without MTP, and 30–37 tok/s with MTP depending on how many drafts were accepted in those runs (43–71%; on new text MTP may give no gain). I do not have published numbers for the layer-streaming path on ~4 GB cards, and I am not quoting multi-request throughput.

AirColibri borrows ideas from AirLLM (layer streaming, selective weight reads) and Colibrì (tiered placement, native MTP speculation), with its own kernels. It is an independent project; those names do not imply endorsement. It is also not the same as the Colibrì int4 containers already on the Hub.

I would be glad to answer questions about the VRAM planner, the safetensors reader, or the Q4 cache. If you try this on a card other than a 3060 Ti, I would like to hear how the streaming path behaves.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/local-llm-generation-on-a-consumer-gpu-layer-streamed-qwen3-5-inference/192001)
