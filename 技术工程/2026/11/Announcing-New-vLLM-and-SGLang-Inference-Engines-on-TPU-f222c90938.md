---
title: "Announcing New vLLM and SGLang Inference Engines on TPU"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/announcing-new-vllm-and-sglang-inference-engines-on-tpu/"
tags: ["vLLM", "SGLang", "TPU推理"]
---

# Announcing New vLLM and SGLang Inference Engines on TPU

Google 发布基于 TorchTPU 的 vLLM 与 SGLang 原生 PyTorch 后端，称在 Ironwood TPU 上性能与成本领先。

[阅读原文](https://developers.googleblog.com/announcing-new-vllm-and-sglang-inference-engines-on-tpu/)

## 内容

This post announces native PyTorch backends for vLLM and SGLang powered by TorchTPU, enabling developers to run and optimize serving workloads using familiar PyTorch tools. Built in collaboration with open-source project maintainers, these engines include optimized TPU kernel implementations, production-ready features like KV cache management with TPU Sync, and disaggregated serving. Public benchmarks demonstrate state-of-the-art performance and industry-leading cost efficiency on Ironwood TPU across long-context and agentic workloads.
