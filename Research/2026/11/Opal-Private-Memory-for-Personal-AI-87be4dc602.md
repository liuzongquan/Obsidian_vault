---
title: "Opal: Private Memory for Personal AI"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.02522"
tags: ["Opal", "私有记忆", "ORAM"]
---

# Opal: Private Memory for Personal AI

提出个人AI私有记忆系统Opal，将推理限制在可信执行环境，检索准确率提升13点。

[阅读原文](https://arxiv.org/abs/2604.02522)

## 内容

arXiv:2604.02522v2 Announce Type: replace-cross
Abstract: Personal AI systems increasingly retain long-term memory of user activity, including documents, emails, messages, meetings, and ambient recordings. Trusted hardware can keep this data private, but struggles to scale with a growing datastore. This pushes the data to external storage, which exposes retrieval access patterns that leak private information to the application provider. Oblivious RAM (ORAM) is a cryptographic primitive that can hide these patterns, but it requires a fixed access budget, precluding the query-dependent traversals that agentic memory systems rely on for accuracy.
We present Opal, a private memory system for personal AI. Our key insight is to decouple all data-dependent reasoning from the bulk of personal data, confining it to the trusted enclave. The untrusted disk then sees only fixed, oblivious memory accesses. This enclave-resident component uses a lightweight knowledge graph to capture personal context that semantic search alone misses and handles continuous ingestion by piggybacking capacity management on every ORAM access. Evaluated on a comprehensive synthetic personal-data pipeline driven by stochastic communication models, Opal improves retrieval accuracy by 13 percentage points over semantic search and achieves 33x higher throughput with 19x lower infrastructure cost than a secure baseline. Opal is under consideration for deployment to millions of users at a major AI provider.
