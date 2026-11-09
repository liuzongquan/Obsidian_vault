---
title: "End-to-End On-Device Quantization-Aware Training for LLMs at Inference Cost"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.00031"
tags: ["ZeroQAT", "零阶QAT", "端侧量化"]
---

# End-to-End On-Device Quantization-Aware Training for LLMs at Inference Cost

用前向梯度估计实现端到端量化感知训练，可在单张8GB GPU微调13B模型、在手机上微调6.7B模型。

[阅读原文](https://arxiv.org/abs/2509.00031)

## 内容

arXiv:2509.00031v3 Announce Type: replace-cross
Abstract: Quantization reduces the deployment cost of large language models (LLMs). However, post-training quantization (PTQ) cannot fine-tune model parameters and often degrades accuracy in low-bit settings, while quantization-aware training (QAT) requires backpropagation and incurs high memory overhead. We propose ZeroQAT, a zeroth-order QAT framework supporting both weight and activation quantization. By using forward-only gradient estimation, ZeroQAT removes backpropagation and substantially reduces memory and computation while retaining end-to-end optimization benefits. We further introduce a lightweight variant of ZeroQAT for quantized fine-tuning, which freezes and pre-quantizes most parameters to further cut memory usage. Experiments show that ZeroQAT consistently outperforms representative PTQ and QAT baselines while requiring significantly less memory. For example, ZeroQAT enables fine-tuning of a 13B model at extremely low bit-widths (e.g., 2-4 bits) on a single 8GB GPU, and even allows fine-tuning a 6.7B model on a OnePlus 12 smartphone, demonstrating its practicality for end-to-end QAT on resource-limited edge devices.
