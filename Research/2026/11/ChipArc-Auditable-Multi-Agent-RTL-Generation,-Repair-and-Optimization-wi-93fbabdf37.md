---
title: "ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37679"
tags: ["ChipArc", "RTL生成", "多智能体"]
---

# ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory

ChipArc用确定性验证器门控的多智能体框架生成与修复RTL，在CVDP非商用子集92题中解决89题。

[阅读原文](https://arxiv.org/abs/2611.37679)

## 内容

arXiv:2611.37679v1 Announce Type: cross
Abstract: Register-transfer level (RTL) code must be both functionally correct and physically efficient in timing, area, and energy, yet LLM-based RTL agents draft plausible designs without being able to certify correctness or reliably guide repair. We present ChipArc, an auditable multi-agent framework in which models propose RTL and diagnose failures while a deterministic controller verifies each candidate and promotes only strictly verified improvements, recording every decision for offline audit. A key design choice is a single verifier-gated global memory shared across concurrent agents: each stores a bounded record of an evaluated repair (hypothesis, change, and verifier-measured outcome), so agents reuse one another's verified experiences across tasks, while excluding current-task and hidden assets (e.g., golden references). Using Kimi K3, ChipArc solves 89 of 92 tasks in CVDP's non-commercial agentic code-generation subset at the lowest mean model cost per pass among the evaluated systems. On the 43 verifier-valid ChipBench Verilog-generation tasks, it solves a mean of 38 tasks, compared with 34 for ACE-RTL and 27 for MAGE. A controlled ablation shows the shared memory raises repair coverage by about 12%. Finally, we carry the same verifier-controlled discipline all the way to physical optimization of a GCD/RSA accelerator, reporting reductions in area, delay, and energy; a bounded formal gate also exposes a protocol bug that both the functional harness and a separate 24-test regression miss.
