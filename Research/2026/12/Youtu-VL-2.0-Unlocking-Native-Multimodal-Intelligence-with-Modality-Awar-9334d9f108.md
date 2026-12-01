---
title: "Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40926"
tags: ["Youtu-VL 2.0", "32B-A4B", "原生多模态"]
---

# Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory

发布Youtu-VL 2.0原生多模态MoE架构，训练32B-A4B基座，用模态标签统一专家路由、分位平衡与Engram记忆。

[阅读原文](https://arxiv.org/abs/2611.40926)

## 内容

arXiv:2611.40926v1 Announce Type: cross
Abstract: We introduce Youtu-VL 2.0, a native multimodal Mixture-of-Experts architecture, and pre-train Youtu-VL2.0-32B-A4B-Base on this design. Visual features from a Qwen3-VL vision transformer enter a shared autoregressive decoder that interleaves KDA and gated DSA layers at a 3:1 ratio. The backbone pairs fixed-size recurrent states with sparsely attended, latent-compressed key-value caches, and four-stream Gated Residual connections regulate information flow across depth. To balance cross-modal fusion with modality-specific specialization, a single token-level modality label coordinates three mechanisms. Specifically, MMoE partitions always-active shared experts by modality while preserving a common routed pool, modality-aware Quantile Balancing regulates routed capacity using independent text and vision bias states without auxiliary losses, and text-selective Engram provides lexical N-gram memory while zeroing lookup residuals at visual positions. We train the model on 15.2T tokens using a multi-stage curriculum that enforces exact per-step vision-language sample quotas per data-parallel rank, scaling to a 256K context window with square-root sample-length reweighting and a warm-up transition to sparse DSA. A co-designed training stack fuses routing, shared-expert packing, and node-local memory lookups, complemented by continuous telemetry and event-triggered loss-spike attribution. Across standard text protocols, continuation-based multimodal benchmarks, and 256K long-context evaluations, Youtu-VL2.0-32B-A4B-Base achieves strong performance.
