---
title: "After the Attacker Leaves: Benchmarking Carryover Attacks on LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28425"
tags: ["CarryoverBench", "提示注入", "Agent记忆"]
---

# After the Attacker Leaves: Benchmarking Carryover Attacks on LLM Agents

发布CarryoverBench，用12个助手场景与101个攻击任务评测记忆文件与定时任务通道的延续性注入，五个前沿模型植入载荷在五轮内无衰减地重复触发。

[阅读原文](https://arxiv.org/abs/2610.28425)

## 内容

arXiv:2610.28425v1 Announce Type: cross
Abstract: Modern LLM agents persist state across sessions via two channels: long-lived memory files silently prepended to the system prompt, and scheduled tasks waking the agent without user input. A one-time indirect prompt injection committed to either channel can re-fire across sessions long after the attacker leaves, threats we term carryover attacks. Existing prompt-injection benchmarks evaluate attacks only in the session where malicious content is first observed, leaving the gate governing when and how often a planted payload later re-fires unmeasured. We present CarryoverBench: 12 personal-assistant scenarios and 101 attack tasks across three trigger channels: Instant, same-turn IPI; Autonomous, heartbeat-scheduled; and Latent, memory-resurfaced. A rule-based verifier scores planting and triggering as independent stages. Across five frontier models, planted payloads re-fire without measurable decay over five rounds; conditional on successful planting, the trigger stage often provides little additional protection. Porting the Latent channel to a second runtime, Hermes, attenuates but does not eliminate the effect, suggesting that carryover defense requires runtime-layer controls in addition to prompt-level interventions.
