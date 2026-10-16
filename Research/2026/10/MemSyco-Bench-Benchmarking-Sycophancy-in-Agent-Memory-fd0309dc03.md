---
title: "MemSyco-Bench: Benchmarking Sycophancy in Agent Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.01071"
tags: ["MemSyco", "智能体记忆", "谄媚"]
---

# MemSyco-Bench: Benchmarking Sycophancy in Agent Memory

提出MemSyco-Bench，评估智能体记忆引发的谄媚问题，覆盖拒绝记忆、范围、冲突、更新和个性化。

[阅读原文](https://arxiv.org/abs/2607.01071)

## 内容

arXiv:2607.01071v3 Announce Type: replace-cross
Abstract: Memory has emerged as a cornerstone of modern LLM-based agents, supporting their evolution from single-turn assistants to long-term collaborators. However, memory is not always beneficial: retrieved memories often induce a critical issue of sycophancy, causing agents to over-align with the user at the cost of factual accuracy or objective reasoning. Despite this emerging risk, existing memory benchmarks primarily evaluate whether memories are correctly stored, retrieved, or updated, while overlooking how retrieved memories influence downstream reasoning and decision-making. To bridge this gap, we propose MemSyco-Bench, a comprehensive benchmark for evaluating memory-induced sycophancy in agent systems. MemSyco-Bench measures when memory should influence a decision and how valid memory should be used. Specifically, it covers five tasks that assess whether agents can reject memory as factual evidence, respect its applicable scope, resolve conflicts between memory and objective evidence, track memory updates, and use valid memory for personalization. All related resources are collected for the community at https://github.com/XMUDeepLIT/MemSyco-Bench.
