---
title: "Personalize-then-Store: Benchmarking and Learning Personalized Memory for Long-horizon Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25535"
tags: ["PerMemBench", "个性化记忆", "长程Agent"]
---

# Personalize-then-Store: Benchmarking and Learning Personalized Memory for Long-horizon Agents

提出首个建模跨用户异质性的个性化记忆基准PerMemBench，并验证会话级存储门控可显著提升记忆保留。

[阅读原文](https://arxiv.org/abs/2605.25535)

## 内容

arXiv:2605.25535v2 Announce Type: replace
Abstract: Existing large language model (LLM) based memory systems apply universal, static policies that overlook a fundamental reality: the contexts that are worth storing in memory are different across users. This misalignment wastes limited memory budget on transient interactions while failing to preserve critical context for longhorizon tasks. To address this gap, we investigate an underexplored question: can LLM based memory systems learn personalized memory policies? We introduce PerMemBench, the first benchmark that jointly models multi domain interaction histories and cross user heterogeneity in agent use patterns to evaluate personalized memory systems. We further present the first empirical study of memory personalization, proposing session-level storage gating, a lightweight framework that selectively bypasses memory operations for transient sessions. Our study confirms that personalization yields substantial retention gains under perfect gating, yet reveals that accurate gating remains an open and critical challenge. Our benchmark and source code are available at https://github.com/yeonjun-in/PerMemBench.
