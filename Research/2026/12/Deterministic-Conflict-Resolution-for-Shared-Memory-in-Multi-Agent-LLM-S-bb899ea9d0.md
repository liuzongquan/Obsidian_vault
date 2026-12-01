---
title: "Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41382"
tags: ["CRT", "共享记忆", "冲突消解"]
---

# Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems

提出零LLM中间件CRT确定性消解多智能体共享记忆冲突，错误覆盖降低67.8%和45.3%。

[阅读原文](https://arxiv.org/abs/2611.41382)

## 内容

arXiv:2611.41382v1 Announce Type: new
Abstract: Multi-agent language model systems increasingly rely on shared, persistent memory to coordinate specialized agents, yet existing memory mechanisms provide limited support for resolving contradictory writes in a deterministic, auditable manner. Conventional approaches such as last-write-wins, summarization, and model-based judging may overwrite valid information, depend on non-deterministic decisions, or allow repeated unsupported claims to gain legitimacy. This paper presents the Conflict Resolution Tracer (CRT), a deterministic, zero-LLM middleware for conflict resolution and concurrency control in shared agent memory. CRT enforces a fixed write pipeline comprising provenance validation, oscillation detection, per-path locking, evidence-based arbitration, and immutable lineage tracking. Conflicting claims are scored deterministically from recency, middleware-verified evidence confidence, and domain-specific historical trust, with agent-reported confidence excluded from arbitration. When competing claims are insufficiently distinguishable, CRT abstains and preserves both alternatives rather than forcing an arbitrary decision. We evaluate CRT on three heterogeneous benchmarks spanning real-world rumor verification, multi-provider question answering, and synthetic multi-agent memory. Compared with last-write-wins, CRT improves selective accuracy on every track, significantly so only on the synthetic MSM benchmark, and lowers the incorrect-overwrite rate by 67.8% on QACC and 45.3% on MSM while deciding fewer cases. These gains come at the cost of lower coverage, an explicit precision-coverage trade-off introduced by abstention. The results show that deterministic middleware can deliver reproducible, auditable conflict resolution while preserving disputed information and reducing silent state corruption.
