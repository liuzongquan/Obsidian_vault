---
title: "Undercurrent: Production-Grade Activation Probing for Live LLM Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37983"
tags: ["Undercurrent", "激活探针", "vLLM"]
---

# Undercurrent: Production-Grade Activation Probing for Live LLM Inference

开源Undercurrent库，在生成过程中对LLM内部激活运行探针，支持内联中止与异步零延迟观测。

[阅读原文](https://arxiv.org/abs/2611.37983)

## 内容

arXiv:2611.37983v1 Announce Type: cross
Abstract: Probes trained on the internal activations of large language models (LLMs) can detect properties such as deception, harmful intent and toxicity, often before any problematic text has been emitted. Existing tooling for reading activations, however, is built for offline interpretability research and does not run inside the serving engines that host production traffic. We present Undercurrent, an open-source (Apache-2.0) Python library that runs activation probes on a model's internal state while it generates. A declarative YAML specification selects which tensors to capture, at which layers and token positions, and which probe receives them. Each extraction point runs either inline, on the generation path where a probe can abort the request before the next token, or asynchronously, on bounded per-request queues with explicit overflow policies so observation adds no latency to the response. Inline probes may be bounded by a timeout with fail-open or fail-closed fallbacks and a circuit breaker. Undercurrent ships adapters for Hugging Face Transformers and for vLLM, where a worker extension maps the rows of each continuously batched forward pass back to per-request token positions. We describe the design, the vLLM integration and its correctness checks, and report measurements from the library's own benchmark harness. Undercurrent is available at https://github.com/wrynx/undercurrent and on PyPI.
