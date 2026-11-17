---
title: "CECAR: Cache & Expert Co-Aware Routing Accelerates On-Device Inference of MoE LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20119"
tags: ["CECAR", "MoE", "端侧推理"]
---

# CECAR: Cache & Expert Co-Aware Routing Accelerates On-Device Inference of MoE LLMs

提出缓存与专家协同感知路由CECAR，16GB显存消费级GPU上Qwen3-30B-A3B达12.5 tokens/s，较常规MoE推理快4.5倍。

[阅读原文](https://arxiv.org/abs/2611.20119)

## 内容

arXiv:2611.20119v1 Announce Type: cross
Abstract: Despite growing interest in on-device LLM deployment, large-scale Mixture-of-Experts (MoE) models remain impractical on resource-constrained devices, as sparse expert activation still requires all expert weights to be memory-resident. To address this, we identify three key observations for on-device MoE inference: (a) cache hit rates are fundamentally bounded even under Belady's optimal policy; (b) these bounds are insufficient for low-latency on-device inference; and (c) prior cache-aware routing based on binary cache presence can induce routing instability. Based on these insights, we propose CECAR (Cache & Expert Co-Aware Routing), a MoE inference system that jointly considers expert routing and cache management. Unlike prior cache-aware routing methods, CECAR uses an ML-based cache policy to predict the expected reuse distance of each expert and prioritizes routing and execution toward experts with smaller predicted reuse distances. On the Qwen3-30B-A3B model, CECAR achieves 12.5 tokens/s on a consumer-grade GPU with only 16 GB of VRAM, where non-resident experts are fetched from SSD, delivering a 4.5x speedup over conventional MoE inference and exceeding the decode speed of baselines that keep the entire model fully resident in DRAM. Code is available at https://github.com/hoonki2002/CECAR.
