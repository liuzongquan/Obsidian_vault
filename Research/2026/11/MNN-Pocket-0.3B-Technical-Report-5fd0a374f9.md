---
title: "MNN-Pocket-0.3B Technical Report"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12311"
tags: ["MNN-Pocket-0.3B", "端侧LLM", "INT4量化"]
---

# MNN-Pocket-0.3B Technical Report

技术报告发布300M参数稠密模型MNN-Pocket-0.3B，INT4部署仅173MB，iPad Pro M5上解码达466 tokens/s，支持32K上下文。

[阅读原文](https://arxiv.org/abs/2611.12311)

## 内容

arXiv:2611.12311v2 Announce Type: replace
Abstract: This technical report presents MNN-Pocket-0.3B, a compact 300M-parameter dense language model designed for efficient on-device deployment and supporting context lengths of up to 32K tokens. With an INT4 deployment footprint of only 173 MB and decoding throughput of up to 466 tokens/s on iPad Pro M5 (Metal), it can be seamlessly integrated into applications on edge devices such as smartphones and smart glasses. MNN-Pocket-0.3B is developed through the co-design of its architecture, data, training pipeline, and inference system. Hardware-aware architecture selection and dependency-aware vocabulary pruning balance model capability with on-device memory and compute constraints. A four-stage pre-training pipeline covering approximately 4.1 trillion high-quality Chinese and English tokens equips the model with broad knowledge and reasoning capabilities. This is followed by a three-stage post-training pipeline comprising instruction fine-tuning, multi-teacher on-policy distillation, and quantization-aware training. Finally, hardware-specific optimizations in the MNN inference engine enable fast, memory-efficient inference and long-context processing. Extensive evaluations demonstrate that MNN-Pocket-0.3B achieves frontier-level performance among models of comparable size, with particularly strong results in Chinese and English knowledge and reasoning, mathematics, coding, and instruction following. It consistently outperforms similarly sized open-source models and even surpasses several 0.5B-parameter models on instruction-following benchmarks. We release MNN-Pocket-0.3B with open weights and ready-to-use MNN deployment packages. We hope it will provide a practical foundation for capable, responsive, and memory-efficient edge applications while advancing research and development in on-device language models.
