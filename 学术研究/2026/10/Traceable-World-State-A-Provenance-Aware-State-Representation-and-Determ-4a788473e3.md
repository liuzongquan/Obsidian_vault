---
title: "Traceable World State: A Provenance-Aware State Representation and Deterministic Replay Framework for Robotic Systems"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12033"
tags: ["TWS", "溯源状态", "确定性回放"]
---

# Traceable World State: A Provenance-Aware State Representation and Deterministic Replay Framework for Robotic Systems

提出TWS可溯源世界状态表示，支持确定性回放与哈希链审计，在Unitree G1轨迹验证。

[阅读原文](https://arxiv.org/abs/2610.12033)

## 内容

arXiv:2610.12033v1 Announce Type: cross
Abstract: Robotic systems operating over extended tasks must maintain a world state assembled from observations arriving at different times, with varying confidence and potential revisions. Conventional representations emphasize latest estimates, hindering fact provenance, decision reproduction, or execution auditing. We present Traceable World State (TWS), a middleware-neutral semantic representation and reference runtime for provenance-aware robot world state. A TWS snapshot captures entities, relations, observations, confidence, and revision metadata. Validated update operations transform snapshots immutably, ordered updates support deterministic replay, and a canonical SHA-256 hash chain ensures tamper-evident logs. We evaluate TWS through schema conformance, complete state lifecycles, deterministic replay, and fault injection. Passing 38 tests across Python 3.10-3.14, the framework detects record corruptions, broken hash links, sequence discontinuities, and world mismatches. Across ten public BEHAVIOR-1K task definitions, TWS imported 153 entities and 146 relations with successful validation. On 103 NVIDIA Unitree G1 simulated trajectories containing 78,369 frames, TWS achieved exact terminal-state replay in all episodes and detected 412/412 injected corruptions with a 1.72% storage overhead over Plain JSONL.
