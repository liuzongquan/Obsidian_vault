---
title: "EPR Attention: Packing distance scoring, adaptive decay & 1 global NoPE head into 64d (-22.2M params, -72.1% Paged KV, TinyLlama-1.1B 4K fix)"
source: "Hugging Face Forums"
category: "英文社区"
score: 80
published: "2026-11-28T22:08:19+08:00"
link: "https://discuss.huggingface.co/t/epr-attention-packing-distance-scoring-adaptive-decay-1-global-nope-head-into-64d-22-2m-params-72-1-paged-kv-tinyllama-1-1b-4k-fix/192775"
tags: ["EPR Attention", "PagedAttention", "TinyLlama-1.1B"]
---

# EPR Attention: Packing distance scoring, adaptive decay & 1 global NoPE head into 64d (-22.2M params, -72.1% Paged KV, TinyLlama-1.1B 4K fix)

作者提出 EPR Attention 模块与自定义 Triton PagedAttention 内核，报告参数减少22.2M、验证困惑度降低26.7%。

[阅读原文](https://discuss.huggingface.co/t/epr-attention-packing-distance-scoring-adaptive-decay-1-global-nope-head-into-64d-22-2m-params-72-1-paged-kv-tinyllama-1-1b-4k-fix/192775)

## 内容

Hi everyone, sharing an experimental drop-in attention module (**EPR Attention**) tested on a single NVIDIA L4 GPU, along with a custom `@triton.jit` PagedAttention kernel and a retrofitted `1.08B` TinyLlama checkpoint hosted on the Hub.

*(Quick upfront disclaimer: I’m relatively new to CS — please ignore dramatic whiteboard variable names like `wormhole` or `vacuum` in the codebase; zero physics mysticism intended! I worked out the core intuition and pruning choices, leaned heavily on AI assistance for the algebraic folding and Triton kernels, and included a 9-pillar `fp64` causality/parity audit script so anyone can verify there’s no data leakage.)*

### Core Idea (`d_r + d_g + 2 = D`, Zero `V` Padding)

Instead of adding separate RNN layers outside standard attention, each `64d` head is packed as `48 + 14 + 2`:

1. **Shared distance subspace (`14d`) + zero-weight norm slots (`2d`)**: Reused across Query and Key, strictly saving `~20%` of `Q/K` matrix weights (`-22.17M` params at `1.1B`) while staying aligned with standard Tensor Core head dimensions.
2. **Zero-value Softmax1 sink**: Folded directly into Triton online-Softmax initial registers (`m_i = v0, l_i = 1.0, acc = 0`) with zero extra memory reads.
3. **Intra-layer local/global split**: `24/32` heads apply RoPE + content-driven log-decay (enabling `BlockMask` tile-skipping and `O(1)` KV-page recycling), while `8/32` (`1` GQA group) use `NoPE` + zero decay to preserve global lookup in every layer.

### Single-L4 (`bfloat16`) Results

* **Track A — Equal-token `1.1B` from-scratch (`FineWeb-Edu`, 300 steps)**: Uses `-22.17M` fewer params (`1,012.3M` vs `1,034.5M`), reaches **`-26.7%` lower validation PPL** (`225.38` vs `307.32` Llama-1.1B FlashAttention-2) at **`97.2%` of native FA2 step speed**, and `-34.1%` lower `4x` extrapolation PPL.
* **Systems — `@triton.jit` PagedAttention & `8K` BlockMask**: Shrinks `1.1B` continuous-batching KV pools (`B=16`, up to `8K`) from `1,357 MB` (standard PagedAttention) to **`379 MB` (`-72.1%`)**; `FlexAttention` `BlockMask` (`W=512`) achieves **`1.63x` faster `8K` Fwd+Bwd**.
* **Track B — 47-min `TinyLlama-1.1B-3T` in-place retrofit (`1.10B -> 1.08B`)**: Removed `22.2M` `3T`-trained `Q/K` weights via `upgrade_hf_llama_to_epr()` and healed on `FineWeb-Edu` for just `9.83M` tokens (`0.00033%` of `3T`, 47 min on 1 L4, no distillation). Retains **`93.9%`** of untouched `3T` 5-benchmark zero-shot accuracy (`58.05%` vs `61.80%`) while fixing out-of-window `[3K:4K]` RoPE collapse from **`13,399.4` → `14.69` PPL** (**`14.71` even with `71.9%` KV evicted at `W=256`**). *(Limitation: 9.8M generic tokens isn’t enough yet to wake up the newly initialized global head on verbatim 5-digit passkey copying, which activates naturally when trained from scratch.)*

### Graph

[![showcase_pure_ml](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/4/e/4edd336fbe7fd9772ff0559bd65d25c9af204a5f_2_690x440.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/4/e/4edd336fbe7fd9772ff0559bd65d25c9af204a5f.jpeg "showcase_pure_ml")

### Links

* **1.08B Retrofitted Weights (`Apache-2.0`)**: [DracenW/TinyLlama-1.1B-EPR-Elastic · Hugging Face](https://huggingface.co/DracenW/TinyLlama-1.1B-EPR-Elastic)
* **GitHub Code, Raw Telemetry & 5-sec `audit_all.py` (`MIT`)**: [GitHub - Dracen-W/epr-attention: Geometry-folded long-context attention: d\_r+d\_g+2=D algebraic folding (-20% Q/K params), Triton Asymmetric PagedAttention (-72% KV cache), verified up to 1.1B. · GitHub](https://github.com/Dracen-W/epr-attention)

Any sanity checks, critiques, or pointers on flaws I might have missed are very welcome! *(Heads up: I’m not always online and don’t check forums constantly, so my replies may be a bit slow — but I’ll read every comment and reply whenever I check back in. Thanks!)*

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/epr-attention-packing-distance-scoring-adaptive-decay-1-global-nope-head-into-64d-22-2m-params-72-1-paged-kv-tinyllama-1-1b-4k-fix/192775)
