---
title: "Understanding Communication Failures in Multi-Agent LLM Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32060"
tags: ["多Agent通信", "失败分类", "共识失效"]
---

# Understanding Communication Failures in Multi-Agent LLM Systems

论文基于 3211 条失败的多轮 Agent 轨迹构建通信失败分类体系，发现失败主要来自纠错恢复与共识决策而非首轮错误。

[阅读原文](https://arxiv.org/abs/2610.32060)

## 内容

arXiv:2610.32060v1 Announce Type: new
Abstract: Multi-agent LLM systems aim to improve reasoning through debate, evidence sharing, and mutual correction, but interaction can also introduce failures that final accuracy alone cannot explain. Agents may converge too early, ignore dissent, suppress correct minority answers, or preserve a wrong framing across rounds. We present a corpus-grounded taxonomy of communication failures, built from 3,211 failed multi-round trajectories across medical QA, coding, finance, multi-hop reasoning, ethics, and embodied text tasks. Using this taxonomy, we analyze failure distributions across datasets and system designs, round-level error dynamics, recovery hardness, majority transitions, minority-signal suppression, and self-reported confidence. We find that failures are dominated by recovery/correction and consensus/decision problems rather than isolated first-round mistakes, with many emerging after agents first observe peer responses. Based on these findings, we recommend stronger disagreement handling, evidence verification, minority-signal preservation, and recovery checks before finalization.
