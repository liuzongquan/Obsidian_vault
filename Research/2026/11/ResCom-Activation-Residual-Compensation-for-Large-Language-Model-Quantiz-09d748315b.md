---
title: "ResCom: Activation Residual Compensation for Large Language Model Quantization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35955"
tags: ["ResCom", "量化残差", "低比特"]
---

# ResCom: Activation Residual Compensation for Large Language Model Quantization

提出ResCom低秩残差补偿激活量化误差，Llama-3-8B 4bit下GSM8K准确率由23.96%升至36.16%。

[阅读原文](https://arxiv.org/abs/2610.35955)

## 内容

arXiv:2610.35955v2 Announce Type: replace-cross
Abstract: Low-bit weight--activation quantization reduces the memory and computation needed to deploy large language models, but activation rounding can still degrade accuracy after calibration. Reconstruction from rounded inputs cannot distinguish activations within the same quantization bin. We propose ResCom, a low-rank correction that uses the activation rounding residual to compensate for the resulting layer-output error. An output-aware calibration procedure selects residual directions by their contribution to output reconstruction and computes the correction in closed form, without gradient training or updates to the calibrated weights. On Llama-3-8B with 4-bit weights and activations, rank-32 attention corrections reduce WikiText-2 perplexity from 7.708 to 7.147, improve MMLU by 2.89 percentage points, and raise five-shot GSM8K accuracy from 23.96 to 36.16 percent. Evaluations on models from 1B to 70B parameters and on held-out C4 test the method beyond this setting. The evaluated FP32 implementation adds 2.25 percent to 4K prefill time; a separate compact-storage implementation retains a 27.7 percent peak-memory reduction relative to FP16.
