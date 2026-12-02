---
title: "FormalClaw: Reliable Agent Communication through Verification-Grounded Protocol"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00411"
tags: ["FormalClaw", "Agent通信协议", "可验证契约"]
---

# FormalClaw: Reliable Agent Communication through Verification-Grounded Protocol

提出FormalClaw通信协议，以可验证契约编码目标与约束，ClawArena上较自然语言精炼提升2.05倍。

[阅读原文](https://arxiv.org/abs/2612.00411)

## 内容

arXiv:2612.00411v1 Announce Type: new
Abstract: Large language model agents are increasingly deployed in domains with real-world consequences, where they operate through complex reasoning processes involving tool use, environment interaction, and multi-agent coordination. This expansion creates a reliability concern beyond existing ad hoc intervention or post hoc moderation: How can agentic communication preserve precise specification without demanding end-to-end formalization? In this paper, we introduce FormalClaw, a verification-grounded communication protocol for agents. FormalClaw replaces unstructured instruction with verifier-checkable contracts that encode goals, assumptions, constraints, and evidence obligations. By making contracts and evidence as communication objects, FormalClaw generalizes formal verification from post-hoc oversight to execution-time communication. We instantiate this protocol across single-agent and multi-agent settings, and our experiments show that FormalClaw contracts can improve agent execution relative to natural-language and programmatic feedback while incurring modest verifier-side latency in our evaluations; on ClawArena, where every refinement method receives the benchmark's per-round feedback, FormalClaw achieves up to a 2.05$\times$ improvement over natural-language refinement for Qwen3.5-2B. Further experiments demonstrate that FormalClaw improves robustness against vulnerability propagation and benefits iterative refinement when benchmark feedback is available.
