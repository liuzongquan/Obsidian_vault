---
title: "Characterizing Energy Consumption in Large Language Models through Design Space Exploration on CPU--GPU Platforms for AI Infrastructure Co-Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40182"
tags: ["能耗测量", "GGUF量化", "LLM推理"]
---

# Characterizing Energy Consumption in Large Language Models through Design Space Exploration on CPU--GPU Platforms for AI Infrastructure Co-Design

用llama.cpp在CPU与V100/A100/H100上测量四种模型五种量化的能耗与生成吞吐。

[阅读原文](https://arxiv.org/abs/2611.40182)

## 内容

arXiv:2611.40182v1 Announce Type: new
Abstract: Large Language Models (LLMs) increase the computational and energy requirements of artificial-intelligence infrastructure. This work presents a Design Space Exploration (DSE) methodology to characterize energy consumption, generation throughput, and microarchitectural behavior of LLM inference on CPU and GPU platforms. Four models and five GGUF quantizations are evaluated using \texttt{llama.cpp} on a CPU-only node and NVIDIA V100, A100, and H100 nodes. The dataset combines whole-node power monitoring, CPU cache counters, and GPU kernel profiling. Reduced precision improves generation throughput to different extents across GPU generations, while the measured GPU kernel mix remains dominated by matrix operations. Importantly, short accelerator runs and differences in node power envelopes constrain cross-platform energy comparisons. These findings provide a measured baseline for energy-aware AI infrastructure co-design, while distinguishing observed system responses from architectural explanations requiring further validation.
