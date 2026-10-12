---
title: "KV-Repurpose: A Testbed for Evaluating Non-Prefix KV-Cache Reuse"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13060"
tags: ["KV-Repurpose", "KV缓存复用", "非前缀"]
---

# KV-Repurpose: A Testbed for Evaluating Non-Prefix KV-Cache Reuse

提出KV-Repurpose系统评估非前缀KV缓存复用，在Zipfian RAG负载下缓存命中率达63.9%，远高于前缀缓存3.3%。

[阅读原文](https://arxiv.org/abs/2610.13060)

## 内容

arXiv:2610.13060v1 Announce Type: new
Abstract: KV-cache reuse in large language model serving is commonly limited to exact prompt prefixes, preventing reuse when the same retrieved document appears after different system prompts, conversation histories, or dynamic metadata. We present KV-Repurpose, an open-source, vLLM-based system for developing and evaluating segment-wise KV-cache reuse beyond exact prefixes. The system combines cache-aware segment scheduling, prompt construction, capacity management, workload generation, and runtime monitoring. Experiments on long-context benchmarks show that naive segment reuse largely preserves output quality for single-document question answering and summarization, while exposing clear limitations in cross-document reasoning. Under a Zipfian RAG-style workload in which 20% of requests share a fixed prefix, KV-Repurpose achieves a substantially higher token-level cache hit rate than prefix caching at the same 30 GB cache capacity, 63.9% versus 3.3%, resulting in lower TTFT. Even with 1 TB of cache capacity, prefix caching reaches only a 17.9% hit rate in this workload. Source code is available under the Apache-2.0 license at https://github.com/taiga333/eval-kv-repurpose.
