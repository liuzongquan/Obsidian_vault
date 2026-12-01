---
title: "Beyond Pairwise Similarity: Efficient Token Compression via Spatiotemporal Basis Construction in Video Large Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41374"
tags: ["MTRC", "视频Token压缩", "VLLM"]
---

# Beyond Pairwise Similarity: Efficient Token Compression via Spatiotemporal Basis Construction in Video Large Language Models

提出MTRC免训练视频LLM token压缩，用时空基重构保留15% token达原模型平均精度。

[阅读原文](https://arxiv.org/abs/2611.41374)

## 内容

arXiv:2611.41374v1 Announce Type: new
Abstract: Although video large language models (VLLMs) demonstrate remarkable video understanding capabilities, excessive visual tokens remain a bottleneck for long-video inference. Existing compression methods typically prune or merge visual tokens based on token similarity. However, is similarity alone sufficient to identify redundancy? In this work, we find that some low-similarity tokens can still be jointly reconstructed from other tokens, indicating that low similarity does not necessarily imply low redundancy. Inspired by sparse representation, in which a signal can be reconstructed from a few basis vectors, we propose MTRC, a training-free compression framework for VLLMs. MTRC constructs a compact spatiotemporal basis set that represents as much video information as possible. Specifically, a Temporal Selection Module (TSM) is designed to reconstruct the current frame using tokens retained from previous frames and add difficult-to-reconstruct tokens to a candidate pool. A Spatial Filtering Module (SFM) is further introduced to jointly reconstruct candidate tokens using a few same-frame tokens and remove redundant content that can be jointly represented. Through the synergy of the two modules, MTRC achieves more efficient video compression. Extensive experiments across four benchmarks and two VLLM backbones validate both the effectiveness and generalizability of MTRC. Notably, on LLaVA-OneVision, MTRC retains only 15\% of visual tokens while achieving 100.2\% of the uncompressed model's average accuracy and delivering a $5.7\times$ speedup in LLM prefilling.
