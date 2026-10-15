---
title: "When Goals Leak Across Relationships: How Cached Goal Representations Shape Cross-Client Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17365"
tags: ["KV缓存", "目标泄漏", "跨客户决策"]
---

# When Goals Leak Across Relationships: How Cached Goal Representations Shape Cross-Client Decisions

在双客户市场场景中测试OLMo-3-7B，22%的决策偏离当前客户目标，线性探针定位并消融竞争客户目标表示可纠正决策。

[阅读原文](https://arxiv.org/abs/2610.17365)

## 内容

arXiv:2610.17365v1 Announce Type: new
Abstract: As LLM agents take on more autonomous roles, they may interact with multiple clients and counterparties whose goals and incentives conflict. If an agent maintains shared inference state across these interactions, information associated with one relationship may influence decisions made for another. We test OLMo-3-7B-Instruct in a controlled two-client environment with 20 market scenarios, where each client is assigned an opposing objective. With shared conversational memory, the model deviates from the current client's objective in 22% of eligible decisions. We then investigate how these goals are represented in the KV cache. Linear probes show that client-goal ownership becomes highly recoverable in middle layers and is concentrated in particular attention heads. We use these results to identify where to intervene in the cache and test whether these representations affect the model's decisions. Ablating the competitor's cached goal representations at these locations shifts the model toward the current client. The effect is larger for heads identified by probing than for randomly selected heads, and larger when ablating goal tokens than matched non-goal tokens from the same client. Our results show that client-specific goal representations persist in the KV cache and can causally influence decisions made for other clients, highlighting the importance of relationship-specific state isolation in persistent LLM agents.
