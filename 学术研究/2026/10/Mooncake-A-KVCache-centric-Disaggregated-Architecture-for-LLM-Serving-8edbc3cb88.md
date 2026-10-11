---
title: "Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 88
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2407.00079"
tags: ["Mooncake", "KVCache", "Kimi服务"]
---

# Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving

介绍Kimi服务架构Mooncake，以KVCache为中心分离预填充与解码，吞吐最高提升525%。

[阅读原文](https://arxiv.org/abs/2407.00079)

## 内容

arXiv:2407.00079v5 Announce Type: replace-cross
Abstract: Mooncake is the serving platform for Kimi, a leading LLM service provided by Moonshot AI. It features a KVCache-centric disaggregated architecture that separates the prefill and decoding clusters. It also leverages the underutilized CPU, DRAM, and SSD resources of the GPU cluster to implement a disaggregated cache of KVCache. The core of Mooncake is its KVCache-centric scheduler, which balances maximizing overall effective throughput while meeting latency-related Service Level Objectives (SLOs). Unlike traditional studies that assume all requests will be processed, Mooncake faces challenges due to highly overloaded scenarios. To mitigate these, we developed a prediction-based early rejection policy. Experiments show that Mooncake excels in long-context scenarios. Compared to the baseline method, Mooncake can achieve up to a 525% increase in throughput in certain simulated scenarios while adhering to SLOs. Under real workloads, Mooncake's innovative architecture enables Kimi to handle 75% more requests.
