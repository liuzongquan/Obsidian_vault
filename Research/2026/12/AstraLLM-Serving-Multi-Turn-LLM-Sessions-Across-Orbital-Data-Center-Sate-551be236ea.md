---
title: "AstraLLM: Serving Multi-Turn LLM Sessions Across Orbital Data-Center Satellites"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40049"
tags: ["AstraLLM", "轨道数据中心", "KV缓存"]
---

# AstraLLM: Serving Multi-Turn LLM Sessions Across Orbital Data-Center Satellites

面向轨道数据中心的多轮LLM服务调度器，首token时间降2.5倍，吞吐超SGLang与Mooncake。

[阅读原文](https://arxiv.org/abs/2611.40049)

## 内容

arXiv:2611.40049v1 Announce Type: cross
Abstract: As the power demand of large language models (LLMs) surges, data centers are moving into space to harness abundant solar power. However, serving multi-turn LLM conversations in orbit breaks a foundational assumption of terrestrial serving systems, which rely on stationary servers to reuse each session's key-value (KV) cache. In space, the satellite holding a session's KV cache continuously drifts away between user turns, becoming a drifting holder. Although this drift adds only minor latency to a single turn, naive scheduling decisions severely overload scarce onboard GPUs and congest inter-satellite links, degrading performance for later requests. We present AstraLLM, the first scheduler designed for multi-turn LLM serving across orbital data centers. AstraLLM jointly selects the serving satellite and KV-cache action for each turn by pricing the congestion its GPU work and cache transfers impose on subsequent requests, while probabilistically spreading traffic across independent gateways. In a packet-level ns-3 simulation built from real Starlink orbits and production LLM traces, AstraLLM reduces mean time to first token (TTFT) by 2.5x compared with the strongest serving system, and serves 1.7x and 2.3x more requests per second than SGLang and Mooncake.
