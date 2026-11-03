---
title: "TLAPS-Bench: Formally Proving Correctness of Real-World System Specifications with TLA+ Proof System"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02849"
tags: ["TLAPS-Bench", "TLA+证明", "智能体证明"]
---

# TLAPS-Bench: Formally Proving Correctness of Real-World System Specifications with TLA+ Proof System

构建TLAPS-Bench，含95份真实系统TLA+规约的265个证明目标，最强模型仅证出44.3%。

[阅读原文](https://arxiv.org/abs/2611.02849)

## 内容

arXiv:2611.02849v1 Announce Type: new
Abstract: TLAPS-Bench is a benchmark and execution harness for constructing machine-checked proofs for real-world system specifications in TLA+ with agentic AI. Proving correctness of complex system specifications requires discovering inductive invariants, reasoning about intricate state transitions, and decomposing proofs into tractable obligations. TLAPS-Bench provides a proof harness that supports iterative proof development atop the TLA+ Proof System (TLAPS), where agents are equipped with proof tools and libraries, with safeguards against reward hacking. Using the harness, we have employed AI agents to prove desired properties for important system specifications that were not proved before, spanning cache coherence, Byzantine consensus, and write-ahead logs. TLAPS-Bench contains 265 proof targets (each encodes a property to prove) from 95 TLA+ specifications of real-world systems. We evaluated frontier AI agents, represented by Codex with GPT models, on a subset of 70 proof targets across 12 specifications. The highest-scoring model, GPT-6.1 Sol (max), proved 31 (44.3%) proof targets. The results show challenges and opportunities in end-to-end proof development.
