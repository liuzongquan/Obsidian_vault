---
title: "Mechanistic Insights into LoRA: Layer Sparsity for Adaptive Fine-Tuning via Path Patching"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34756"
tags: ["Adaptive-LoRA", "层稀疏", "路径修补"]
---

# Mechanistic Insights into LoRA: Layer Sparsity for Adaptive Fine-Tuning via Path Patching

机制分析显示LoRA效应层间稀疏且任务相关，Adaptive-LoRA仅用30%层即优于全层。

[阅读原文](https://arxiv.org/abs/2610.34756)

## 内容

arXiv:2610.34756v1 Announce Type: cross
Abstract: Low-Rank Adaptation (LoRA) has emerged as the dominant paradigm for parameter-efficient fine-tuning of large language models. Standard all-layer LoRA applies adaptation throughout the transformer, despite heterogeneous contributions from its components. In this work, we conduct a systematic mechanistic interpretability analysis to understand how LoRA affects model internals. We observe that LoRA's adaptation effect is highly non-uniform, with significant component-wise and layer-wise sparsity. Most critically, we find that important layers are highly task-dependent, with limited overlap across tasks. Motivated by these insights, we propose Adaptive-LoRA, a calibration-driven method that automatically identifies task-specific layers via frozen-base zero-ablation, enabling efficient layer selection without exhaustive search. Extensive experiments on Qwen2.5-1.5B across 11 diverse reasoning tasks demonstrate that Adaptive-LoRA outperforms full-layer LoRA while using only 30% of layers, achieving a $3.5\times$ reduction in adapter parameters. This work bridges mechanistic interpretability and practical efficiency, providing both fundamental insights and a principled approach for adaptive fine-tuning.
