---
title: "GateSight: Recurrent Memory Anticipates Attention Memory for Query-Agnostic KV Eviction in Hybrid LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.14754"
tags: ["GateSight", "KV淘汰", "混合模型"]
---

# GateSight: Recurrent Memory Anticipates Attention Memory for Query-Agnostic KV Eviction in Hybrid LLMs

用GDN循环记忆信号预测KV重要性，10%预算下保留98.8%语义精度，解码吞吐提升5.2至12.2倍。

[阅读原文](https://arxiv.org/abs/2610.14754)

## 内容

arXiv:2610.14754v2 Announce Type: replace
Abstract: While hybrid language models improve efficiency by replacing most attention layers with fixed-state Gated DeltaNet (GDN) blocks, their remaining attention key-value (KV) cache still grows linearly, bottlenecking long-context serving. Evicting unimportant KV entries mitigates this bottleneck, yet shared-prefix reuse and long-chain reasoning require estimating importance before future queries or reasoning steps arrive. Designed for full-attention models, existing query-agnostic methods score attention layers in isolation and overlook recurrent GDN signals: training-free heuristics lose semantic salience, while prompt-reconstruction methods incur high overhead and underweight reasoning context. Analyzing leave-one-out continuation utility, we find that recurrent memory anticipates attention needs: native GDN write, decay, and value-norm signals nonlinearly predict future KV utility without positional features. We propose GateSight, which scores KV entries in linear time solely from preceding GDN signals via lightweight, position-free MLPs trained once on generic text. Across 27B and 125B Qwen3.8 hybrids on 262K prefill and 32K reasoning benchmarks, GateSight retains up to 98.8% of full-cache semantic accuracy at a 10% budget, outperforms reconstruction baselines by 6.7-21.8 points on multi-turn QA and math reasoning (reaching 90.6% on AIME24/25), and boosts 260K decoding throughput by 5.2x-12.2x at under 1.4% scoring latency.
