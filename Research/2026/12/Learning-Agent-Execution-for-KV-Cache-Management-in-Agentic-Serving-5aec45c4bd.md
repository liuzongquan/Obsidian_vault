---
title: "Learning Agent Execution for KV-Cache Management in Agentic Serving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.14624"
tags: ["CacheScout", "KV缓存", "多智能体服务"]
---

# Learning Agent Execution for KV-Cache Management in Agentic Serving

提出在线学习智能体执行模式的KV缓存管理层CacheScout，命中率升38个百分点，TTFT降78%。

[阅读原文](https://arxiv.org/abs/2608.14624)

## 内容

arXiv:2608.14624v2 Announce Type: replace
Abstract: Multi-agent LLM applications are gaining wide adoption, in which each user task is handled by several specialized agents, and each agent repeatedly revisits its own growing history, creating substantial opportunities for prefix KV-cache reuse. Existing LLM serving systems manage the KV cache in two ways. The first manages it reactively with recency-based policies, which can evict the KV cache of an agent's context before the agent's next request, significantly increasing latency and reducing throughput. The second leverages agent-level information to guide eviction and prefetching. However, these systems need prior knowledge of the application, either an agent graph declared by the operator or a model trained offline. Our key insight is that future KV-cache reuse is determined by agent execution and thus can be learned online. We present CacheScout, an agent-aware KV-cache runtime layer for multi-agent LLM serving that needs no agent graph or offline training. CacheScout learns agent transitions online and uses them to guide cache eviction and prefetching, without modifying the serving engine. We evaluate CacheScout on real-world multi-agent workloads with two hybrid models against state-of-the-art KV-cache management systems. Compared with vLLM, CacheScout improves the GPU KV-cache hit rate by up to 38 percentage points, reduces mean time to first token (TTFT) by up to 78%, lowers mean per-request end-to-end latency by up to 53%, and increases request throughput by up to 15%.
