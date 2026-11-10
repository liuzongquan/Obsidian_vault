---
title: "Hibana: Fast Agentic Inference on Unified-Memory Devices"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10469"
tags: ["Hibana", "统一内存推理", "智能体加速"]
---

# Hibana: Fast Agentic Inference on Unified-Memory Devices

提出面向统一内存设备的推理引擎Hibana，在DGX Spark上比vLLM等框架每小时多完成3.4倍智能体任务。

[阅读原文](https://arxiv.org/abs/2611.10469)

## 内容

arXiv:2611.10469v1 Announce Type: cross
Abstract: Local AI promises capable personal assistants that run on users' own devices, keeping data and computation under their control. Open-weight models that fit on local devices can now handle practical tasks such as coding. Yet current inference engines fall short. Popular engines such as vLLM and SGLang target datacenter GPUs with dedicated host memory, while local engines underuse the memory hierarchy of unified-memory devices. We present Hibana, an inference engine for unified-memory devices that co-optimizes model representation, memory management, and decoding strategy. Model surgery, the process of editing a trained model's architecture to suit its hardware, changes how the model computes, shrinking its memory footprint and data movement. Unified-memory management preserves each agent's state across turns, so long-running agents can resume instantly instead of recomputing their state. Adaptive speculation generates several tokens per step. Hibana codesigns these features around the shared memory capacity and limited bandwidth of unified-memory systems-on-chip to support local multi-agent workloads. On a single DGX Spark serving Qwen and Nemotron models of up to 125B parameters, Hibana completes up to 3.4$\times$ more agentic tasks per hour and delivers up to 3.9$\times$ higher decoding throughput than other established frameworks such as vLLM, NVIDIA Flare, llama.cpp, and TensorFold. Code is available at https://github.com/sharar-project/hibana.
