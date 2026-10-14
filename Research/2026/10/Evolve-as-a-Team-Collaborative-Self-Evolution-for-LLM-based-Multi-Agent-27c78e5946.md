---
title: "Evolve as a Team: Collaborative Self-Evolution for LLM-based Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.29790"
tags: ["Meta-Team", "多智能体自进化", "协作"]
---

# Evolve as a Team: Collaborative Self-Evolution for LLM-based Multi-Agent Systems

提出Meta-Team经验驱动多智能体自进化框架，保留执行上下文并协调任务后通信，在六个长程智能体基准持续优于单智能体、手工MAS和先前进化方法。

[阅读原文](https://arxiv.org/abs/2605.29790)

## 内容

arXiv:2605.29790v2 Announce Type: replace-cross
Abstract: LLM-based multi-agent systems (MAS) have emerged as an effective paradigm for complex and long-horizon tasks. However, in real-world tasks, MAS often exhibit various failures during execution and such failures are difficult to eliminate during design. This motivates experience-driven MAS evolution, where a system improves based on its own execution experience. Yet such evolution is challenging because MAS experience is prolonged and intricate, interleaving multiple agents' execution chains and communication messages, which makes it difficult to identify what should be improved. To address this challenge, we propose Meta-Team, an experience-driven MAS evolution framework based on collaborative self-evolution. Meta-Team preserves the execution context of each agent and coordinates post-task communication, enabling agents to exchange distributed evidence for evolution. Building on this design, Meta-Team conducts multi-scale self-evolution, transforming execution experience into reusable improvements to agent behaviors, inter-agent coordination, and team-level organization. Across six long-horizon agent benchmarks, Meta-Team consistently outperforms single-agent systems, hand-crafted MAS, and prior MAS evolution methods; further analyses demonstrate that Meta-Team enables more reliable and scalable MAS self-evolution.
