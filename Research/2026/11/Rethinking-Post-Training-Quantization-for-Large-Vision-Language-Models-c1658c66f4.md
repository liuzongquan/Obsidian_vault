---
title: "Rethinking Post-Training Quantization for Large Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32096"
tags: ["RRQ", "W4A4量化", "LVLM"]
---

# Rethinking Post-Training Quantization for Large Vision-Language Models

提出旋转加精炼量化RRQ，W4A4下8B模型保留96%以上全精度性能，基线不足8%。

[阅读原文](https://arxiv.org/abs/2611.32096)

## 内容

arXiv:2611.32096v1 Announce Type: new
Abstract: Post-training quantization (PTQ) compresses large vision-language models (LVLMs) by calibrating quantization parameters on a small dataset without retraining. However, despite increasingly sophisticated calibration strategies, prior methods suffer substantial performance degradation under low-bit weight--activation quantization. To understand this degradation, we locate where quantization error is concentrated and examine the corresponding weight and activation distributions. We observe that a few outliers dominate the ranges shared by per-channel (PC) weights and per-token (PT) activations, leaving insufficient resolution for most values and mapping many of them to zero. These findings motivate a shift in focus from calibration refinement to the underlying quantization representation. We therefore present Rotate-and-Refine Quantization (RRQ) as a simple, effective baseline for LVLM PTQ, combining local Hadamard transforms with group quantization and efficient group-aware execution. Across 8 multimodal tasks and diverse quantization settings, RRQ substantially outperforms baselines while reducing inference time and memory usage. At W4A4, it retains over 96\% of full-precision performance on 8B models and over 99\% on a 32B model, compared with less than 8\% for these baselines. The source code is publicly available at https://github.com/kmc3661/RRQ
