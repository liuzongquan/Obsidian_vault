---
title: "I built a zero-Python local LLM inference server in Java 25 (Panama FFM + CUDA/FlashInfer/Marlin + ONNX GenAI): running Qwen3.8-27B-FP8 on one 40GB GPU down to 0.3B-3.8B models on CPU/NPU"
source: "Hugging Face Forums"
category: "英文社区"
score: 79
published: "2026-11-18T04:04:54+08:00"
link: "https://discuss.huggingface.co/t/i-built-a-zero-python-local-llm-inference-server-in-java-25-panama-ffm-cuda-flashinfer-marlin-onnx-genai-running-qwen3-8-27b-fp8-on-one-40gb-gpu-down-to-0-3b-3-8b-models-on-cpu-npu/191994"
tags: ["smile.llm", "Qwen3.8-27B-FP8", "Java 25 FFM"]
---

# I built a zero-Python local LLM inference server in Java 25 (Panama FFM + CUDA/FlashInfer/Marlin + ONNX GenAI): running Qwen3.8-27B-FP8 on one 40GB GPU down to 0.3B-3.8B models on CPU/NPU

开发者用 Java 25 Panama FFM 直驱 CUDA/FlashInfer/Marlin 与 ONNX GenAI，在单张 40GB GPU 运行 Qwen3.8-27B-FP8，MTP 投机解码达约 78-80 tok/s。

[阅读原文](https://discuss.huggingface.co/t/i-built-a-zero-python-local-llm-inference-server-in-java-25-panama-ffm-cuda-flashinfer-marlin-onnx-genai-running-qwen3-8-27b-fp8-on-one-40gb-gpu-down-to-0-3b-3-8b-models-on-cpu-npu/191994)

## 内容

Over the past year, while building out the local LLM stack (`smile.llm`, `smile.onnx.genai`, and `smile-serve`) inside [SMILE](https://github.com/haifengl/smile), I wanted to see if we could run a production continuous-batching LLM engine without a single line of Python in the runtime container.

Instead of wrapping `vLLM` or `SGLang` in a Python subprocess, `smile.llm` drives a native C++/CUDA bridge (`libsmile_torch`, compiled with `FlashInfer` and vendored generalized `Marlin` kernels) and `onnxruntime-genai` directly from Java 25 using Project Panama’s Foreign Function & Memory API (`java.lang.foreign` `MemorySegment` and `jextract` `MethodHandle` downcalls).

Here is what is under the hood in 7.3.0, how it performs on both multi-GPU servers and resource-constrained devices, and what we are building next.

### 1. Fitting `Qwen3.8-27B-FP8` on a Single 40 GB Card (`~36 tok/s` plain → `~78-80 tok/s` with MTP Speculation)

Qwen 3.5 and 3.8 use a hybrid architecture that mixes linear attention (`GatedDeltaNet`) across most layers with full gated attention on the rest, plus a native multi-token prediction (MTP) draft head and vision tower.

Getting `Qwen/Qwen3.8-27B-FP8` (block-128 FP8 weights, ~29 GB on disk) to run fast on a single 40 GB GPU required three specific fixes:

* If the model constructor allocates standard BF16 weight shells before loading the quantized checkpoint, a 27B model peaks at 38.9 GB and immediately OOMs a 40 GB card. We added a placeholder GEMM initializer (`ParameterInit.placeholderGemms()`) that constructs `1x1` shells until `Fp8BlockMarlinLinear` repacks the 1-byte FP8 weights and group-128 scales (`smile_marlin_fp8_repack_weight`, with the 2^{120} FP8 exponent bias folded in). Teacher-forced log-probs match vLLM’s Marlin FP8 within `0.0037` on average (380/384 top-1 agreement).
* On the `GatedDeltaNet` recurrent layers, we replaced the shared-memory reference kernel with a register-resident kernel (`gated_delta_recurrent_fast_kernel`, cutting per-layer recurrent cost from `122 us` down to `10 us`) and fused the decode conv update, q/k/v split, gate math, and recurrent rule (`smile_gated_delta_decode_fused`, collapsing ~25 kernel launches into 2).
* When we first wired up Qwen’s native MTP speculative decoding head (`speculative-tokens=3`), it was actually 15% slower than plain decode (~50% accept rate) because the draft head only saw the current round’s draft tokens. Giving the MTP head its own persistent prefix KV cache (`SMILE_MTP_HISTORY=1`), restoring saved DeltaNet recurrent states on partial accepts (`SMILE_MTP_VERIFY_CHECKPOINT_REPLAY=1`), and capturing the verify forward pass as a CUDA graph lifted draft acceptance to `~77%`.

On a single A100-40GB (batch 1, FlashInfer + decode/verify CUDA graphs), `Qwen3.8-27B-FP8` runs at `~36 tok/s` plain decode and `~78-80 tok/s` with MTP speculation. On BF16 TP=4, single-request speed jumps `2.8x` (`18.7 tok/s` → `52.8 tok/s`), and batched speculation scales up to `811 tok/s` across 48 concurrent requests (`906 tok/s` plain step throughput at full saturation).

### 2. `Llama-3.1-8B-Instruct` Continuous Batching (BF16 & AWQ INT4 Marlin)

For `Llama-3.1` / `3.2` / `3.3`, the AWQ/GPTQ loader batch-reads each `.safetensors` shard once and packs int4 weights directly into Marlin layout in parallel with no FP16 round-trip.

At `max-batch-size=48` (`temperature=0`, 512 new tokens on 1x A100 40GB with FlashInfer and decode CUDA graphs):

* `meta-llama/Llama-3.1-8B-Instruct` (BF16 dense): `2,087 tok/s` step throughput (`~2,036 tok/s` aggregate, `23 ms/step`).
* `hugging-quants/Meta-Llama-3.1-8B-Instruct-AWQ-INT4` (Marlin INT4): `2,667 tok/s` step throughput (`~2,543 tok/s` aggregate, `18 ms/step`).

### 3. `MiniMax-M3.1-Flash` (428B Total / 23B Active MoE) with Block-Sparse Attention & DSpark

We also implemented `MiniMax-M3` and `MiniMax-M3.1-Flash` (3 dense + 57 sparse-MoE layers with 128 routed experts, top-4 sigmoid routing, and multimodal image/video encoding):

* Routed experts stay NVFP4-resident on device (`smile_marlin_moe_nvfp4_gemm` with E4M3 group-16 scales), while non-expert weights run tensor-parallel across ranks so the model fits in `~31.5-32 GiB` per GPU across 8x 40GB cards.
* On MiniMax Sparse Attention (MSA) layers, an index branch scores 128-token KV blocks and `smile_sparse_decode_attention` attends only over each query’s top-16 blocks plus its local block straight from the paged KV pool. Because nothing is quadratic in sequence length, 16k and 30k contexts decode in `6.5 ms` and `9.2 ms/step`.
* With the 2.3 GB `dspark/` draft model enabled (proposing 7 draft tokens verified in one CUDA-graph target forward pass with rank-256 Markov transition sampling), single-stream decode jumps `2.2x` from `39 tok/s` (`25.4 ms/tok`) to `85 tok/s` (`11.7 ms/tok`).

### 4. `ONNX Runtime GenAI` (`smile.onnx.genai`) for Low-Resource Devices (CPU, NPU, DirectML)

Not every machine has an NVIDIA data-center GPU. When a native CUDA checkpoint isn’t selected, `smile-serve` (`latest-native` and `latest`) runs our Panama FFM bindings over the **ONNX Runtime GenAI** C API (`smile.onnx.genai`), which also includes an offline Microsoft Olive conversion helper (`smile.chat.Olive`).

When opening a model with `SMILE_ONNX_GENAI_PROVIDER=auto`, the runtime automatically cascades through available hardware execution providers:  
`CUDA -> AMD RyzenAI NPU -> Intel OpenVINO NPU -> Qualcomm QNN -> Windows DirectML -> CPU`

The GraalVM native container (`ghcr.io/haifengl/smile-serve:latest-native`, `linux/amd64` and `linux/arm64`) is `~375 MB`, starts in `0.5s`, and idles at just `~115 MiB` RAM before loading a model. That makes it practical to run INT4/INT8 GenAI models on laptops, mini-PCs, ARM64 boards, and CPU/NPU edge boxes with very limited memory.

Popular GenAI-ready checkpoints supported out of the box on constrained hardware (`deep/ONNX_GENAI.md`):

* Ultra-lightweight (`< 1 GB` to `~2 GiB` RAM): `Prince-1/ERNIE-4.5-0.3B-Onnx` (0.3B), `Arm/gemma-3-1b-instruct-onnx-genai-int4-emb-int8` (1B INT4), and `onnx-community/Qwen3-1.7B-ONNX` (1.7B, runs in `~1.8 GiB` RAM).
* Compact 3B-4B class (`~2.5 GiB` to `~3.5 GiB` RAM): `onnx-community/Llama-3.2-3B-Instruct-GENAI-ONNX` (`~2.5 GiB` RAM), `onnx-community/Granite-4.1-3b-Onnx`, `HuggingFaceTB/SmolLM3-3B`, `microsoft/Phi-4-mini-instruct-onnx` (3.8B, `~3 GiB` total RSS loaded), and `microsoft/Phi-4-mini-reasoning-onnx`.
* Mid-size 6B-14B & NPU-targeted packages: `amd/chatglm3-6b-onnx-ryzenai-npu` (RyzenAI NPU), `onnxruntime/DeepSeek-R1-Distill-ONNX`, `onnx-community/Mistral-7B-Instruct-v0.3`, `onnx-community/Granite-4.1-8b-Onnx`, `onnx-community/Nemotron-Cascade-8B`, and `microsoft/phi-4-onnx` (14B INT4, `~10 GiB` RAM).
* Multimodal vision & audio on edge devices: `microsoft/Phi-3.5-vision-instruct-onnx`, `microsoft/Phi-4-multimodal-instruct-onnx`, and `tonythethompson/Whisper-Tiny-GenAI-ONNX`.

### 5. Roadmap: Native `DeepSeek-v4.1` and `GLM-5.3` Arriving Soon

Right now we are actively building native `smile.llm` implementations and custom CUDA kernels for **DeepSeek-v4.1** and **GLM-5.3**, which will be released soon alongside our existing Llama, Qwen 3.5/3.8, and MiniMax-M3 stacks.

### 6. Engine Scheduling, Radix Prefix Cache & Quick Start

`InferenceEngine` uses Fluid Injection admission, chunked prefill (`prefill-token-budget=2048`), Instant Eviction on client disconnect, and a 16-token paged `KvCachePool` backed by a compressed `RadixCache` (including `fp8_e4m3` KV support for 2x context capacity and hybrid DeltaNet prefix replay). Chat templates (`Qwen3ChatTemplate`, `MiniMaxChatTemplate`) and structured tool-call parsers are ported byte-for-byte in Java with no Python `jinja2` dependency.

```
# NVIDIA GPU image (CUDA 13.4, FlashInfer + Marlin FP8 + MTP speculation)
docker run -it --rm --gpus all -p 8888:8080 \
  -v /path/to/models:/model \
  -e JAVA_OPTS_APPEND="-Dsmile.chat.model=Qwen/Qwen3.8-27B-FP8 -Dsmile.chat.devices=0 -Dsmile.chat.mem-fraction-static=0.93" \
  ghcr.io/haifengl/smile-serve:latest-gpu

# Low-resource CPU / NPU / DirectML native image (~375 MB, ~115 MiB idle, ~3 GiB with Phi-4-mini)
docker run -it --rm -p 8888:8080 \
  -v $(pwd)/models:/model \
  -e SMILE_CHAT_MODEL=microsoft/Phi-4-mini-instruct-onnx \
  ghcr.io/haifengl/smile-serve:latest-native
```

The server exposes an OpenAI-compatible `/api/v1/chat/completions` and `/api/v1/models` API (with dynamic `/load`, `/reload`, `/unload`), plus a bundled React Web UI at `http://localhost:8888`.

Source code, kernel benchmarks, and architecture docs are at [GitHub - haifengl/smile: Statistical Machine Intelligence & Learning Engine · GitHub](https://github.com/haifengl/smile) (see `deep/LLM.md`, `deep/ONNX_GENAI.md`, and `serve/README.md`; `smile-deep` is GPLv3, `smile-serve` is AGPLv3, with commercial licensing at <https://aihalo.dev>).

If anyone else here is hacking on custom FlashInfer / Marlin FP8 kernels, testing `DeepSeek-v4.1` or `GLM-5.3` quantization layouts, or running `onnxruntime-genai` on RyzenAI / OpenVINO NPUs, I would love to swap notes.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/i-built-a-zero-python-local-llm-inference-server-in-java-25-panama-ffm-cuda-flashinfer-marlin-onnx-genai-running-qwen3-8-27b-fp8-on-one-40gb-gpu-down-to-0-3b-3-8b-models-on-cpu-npu/191994)
