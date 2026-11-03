---
title: "Ripple: Deadline-Aware CPU-GPU Sharing for Embodied Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01067"
tags: ["Ripple", "CPU-GPU共享", "具身推理"]
---

# Ripple: Deadline-Aware CPU-GPU Sharing for Embodied Inference

提出Ripple协同调度器，将推理分为可暂停层单元并按CPU截止时间预算调节GPU内存，满足2%截止目标。

[阅读原文](https://arxiv.org/abs/2611.01067)

## 内容

arXiv:2611.01067v1 Announce Type: cross
Abstract: Unified-memory edge devices increasingly run LLM/VLM inference alongside time-critical CPU tasks for perception and control. GPU memory traffic can overwhelm these tasks, yet platforms such as DGX Spark expose neither bandwidth counters nor direct bandwidth regulation. We present Ripple, a CPU-GPU co-scheduler that combines model-derived GPU memory volumes with CPU completion feedback to regulate interference. Ripple divides inference into pausable, layer-based units and translates each CPU job's deadline slack into a GPU-byte budget, admitting work within the budgets of all overlapping jobs. Online updates track changing interference, while deadline-aware pacing and judicious SM footprint narrowing preserve inference progress. Implemented with SGLang engine hooks and a central scheduler, we evaluate Ripple on DGX Spark with four robotic CPU task mixes and LLM/VLM inference. It is the only evaluated approach that consistently meets the 2% CPU deadline-miss target and VLM deadlines across the tested deadline settings while retaining best-effort LLM throughput.
