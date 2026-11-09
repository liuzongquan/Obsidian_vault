---
title: "Atik: A Shared-Mesh Transformer Accelerator for RISC-V"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09522"
tags: ["Atik", "RISC-V", "Transformer加速器"]
---

# Atik: A Shared-Mesh Transformer Accelerator for RISC-V

论文提出基于 RocketChip 的共享 MAC 阵列 Transformer 加速器 Atik，8x8 配置达 31.5 倍矩阵乘与 225.8 倍注意力加速。

[阅读原文](https://arxiv.org/abs/2611.09522)

## 内容

arXiv:2611.09522v1 Announce Type: new
Abstract: Transformer inference repeatedly invokes dense matrix multiplication and attention, including its data-dependent softmax normalization. We present Atik, an open-source RoCC accelerator for RocketChip that executes matrix multiplication and dense attention through one shared fixed-point MAC mesh. Atik accepts and returns BF16 tensors, uses a streaming online-softmax schedule that never materializes the full score matrix, and is invoked through a small descriptor-based ABI. We evaluate three meshes cycle-by-cycle on FireSim and report standalone Sky130 physical-design area. Across 137 logged FireSim test records, all tests pass their benchmark tolerance with zero reported output mismatches. Relative to the same scalar Rocket BF16 reference, the 8x8 configuration reaches 31.5x peak matmul speedup and 225.8x peak attention speedup. Hybrid projections for the single-layer workload-derived C models, using directly measured accelerator-kernel cycles, give aggregate speedups of 44.2x, 77.1x, and 32.3x for ViT, TinyBERT, and GPT-2 prefill, respectively; these are not full-model hardware replays.
